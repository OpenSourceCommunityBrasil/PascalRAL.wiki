[Home](home) \> [MQTT](mqtt) \> Broker MQTT
# Broker MQTT

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** o `TRALMQTTBroker` é um broker MQTT 3.1.1 e 5.0 completo dentro do
seu programa, e é também um servidor RAL: os plugins de segurança e as autenticações
que você já usa no REST valem para quem conecta por MQTT.

**Você vai precisar:** o pacote `RALModuleMQTTPackage`; para TLS, a OpenSSL e um
certificado.

## Na IDE, sem código

1. Coloque um `TRALMQTTBroker` (paleta **RAL - Server**).
2. `Port` é a porta MQTT (1883). `TLSPort` (8883) só abre com `SSL.Enabled`,
   `SSL.CertFile` e `SSL.KeyFile`. `WebSocketPort` abre MQTT sobre WebSocket
   (`WebSocketTLS` para wss, caminho em `WebSocketPath`); ali o broker responde um
   ping do WebSocket por vez (pings que chegam com o pong anterior ainda na fila ficam
   sem resposta, como a RFC 6455 permite).
3. Quem pode entrar: `AllowAnonymous` é False, como no Mosquitto 2. Ou liste
   `Users` (`nome=senha`, uma por linha; o nome diferencia maiúsculas), ou ligue um
   autenticador do RAL ([autenticação](autenticacao)) ao broker como a qualquer
   servidor, ou decida em `OnConnect` (e diga quem o cliente é em `AClient.User`).
4. Clique com o botão direito e escolha **Testar portas**: diz se as portas estão
   livres e se o certificado carrega, sem ligar o broker.
5. `Active := True`.

## O que ele faz

| recurso | onde |
|---|---|
| QoS 0, 1 e 2, mensagens retidas, will (com atraso no 5.0) | sempre |
| sessão que sobrevive à desconexão e ao reinício do broker | `SessionStore` (`mskFile` grava em `DataFolder`; `mskMemory` não guarda) |
| assinatura compartilhada (`$share/grupo/filtro`) | sempre (5.0) |
| permissões por usuário, cliente e tópico | `Permissions` |
| autenticação SCRAM (5.0) | `AuthMethods` (`SCRAM-SHA-256`...), usuários de `Users` ou `OnSCRAMCredential` |
| senha que é um token (JWT) | `PasswordIsToken` |
| estatísticas em `$SYS/broker/...` | `SysTopics`, a cada `SysInterval` segundos |
| limites | todos ligados por padrão, 0 desliga ([Limites](#limites)): `MaxConnections` (10 000), `MaxPacketSize` (16 MB), `MaxQueuedMessages` (1000 por sessão), `MaxOutboxSize` (16 MB guardados para um cliente que não lê), `MaxSessions` (100 000), `MaxSessionsPerUser` (10 000), `MaxSubscriptions` (10 000 por sessão), `MaxRetainedMessages` (100 000), `MaxRetainedSize` (1 GB), `MaxTopicLevels` (256), `MaxSessionExpiry` (7 dias; vale no CONNECT, no DISCONNECT, para o 3.1.1 sem Clean Session e para o MQTT-SN), `MaximumQoS`; antes do CONNECT: `MaxConnectSize` (256 KB), `MaxPendingPerAddress` (256), `ConnectTimeout` (30 s) |
| clientes MQTT-SN | um `TRALMQTTSNGateway` ligado ao broker ([MQTT-SN](mqtt-sn)) |
| HTTP | um `TRALMQTTRestModule` num servidor RAL ([ponte REST](mqtt-rest)) |

### Quem é o usuário

O usuário que as `Permissions` julgam é o que a autenticação provou, nunca o
`UserName` que o cliente declara: o `Identity.Name` do autenticador ligado (o `sub`
de um token com `PasswordIsToken`), o nome de `Users` cuja senha conferiu, ou o
usuário do SCRAM. Um `UserName` diferente do provado é recusado (0x86). Sem
autenticação nenhuma (`AllowAnonymous`), o cliente é o usuário vazio. Um `OnConnect`
ou `OnAuthChallenge` que autentica por conta própria pode pôr o usuário em
`AClient.User`; quando o `OnConnect` aceita um cliente que nada mais provou e deixa
`AClient.User` vazio, o `UserName` declarado vira o usuário (a aplicação julgou aquele
nome), e as regras por usuário, o `%u`, o dono do `ClientID` e o `MaxSessionsPerUser`
valem para ele.

O `ClientID` é do usuário cuja sessão o usa: outro usuário não retoma, não derruba e
não limpa essa sessão (0x85, "Client Identifier not valid"); o mesmo usuário assume
como antes (o anterior recebe 0x8E e nada mais que ele mande é atendido).

O diário guarda o usuário de cada sessão: depois de um reinício ela continua sendo
dele, e as `Permissions` julgam o que chega para ela como ele. Só uma sessão de um
diário gravado por uma versão anterior não tem usuário: o primeiro que a retoma fica
com ela, e o que estava na fila e ele não pode ler é descartado.

### Permissões

Cada item de `Permissions` tem `User`, `ClientID`, `TopicFilter`, `Access`
(leitura, escrita ou as duas) e `Allow`. O primeiro item que casa decide. Sem nenhum
item, tudo é permitido; com itens, o que nenhum casa é recusado. No filtro, `%u` é o
usuário e `%c` o identificador do cliente, cada um como um nível literal: `casa/%u/#`
dá a cada um a sua pasta. Uma regra com `%u` ou `%c` não vale para um valor vazio nem
para um que tenha `+`, `#` ou `/` (um ClientID `#` não vira curinga - o CVE-2017-7650
do Mosquitto). O will é uma publicação do usuário: um will em tópico que ele não pode
escrever é recusado já no CONNECT (0x87), e um will com curinga ou em tópico `$` é
recusado com 0x90 (no 3.1.1 a conexão fecha sem CONNACK).

### Antes do CONNECT

Cada conexão aceita passa pelos plugins de endereço do servidor (listas, força bruta,
inundação) antes de mandar qualquer coisa: um endereço da lista negra ou bloqueado é
fechado na hora. Por isso uma inundação ou um rate limit conta a conexão duas vezes,
no accept e no CONNECT. Até o CONNECT ser aceito, um pacote que passa de `MaxConnectSize`
(256 KB) fecha a conexão, um endereço (IPv4, ou IPv6 por /64) tem no máximo
`MaxPendingPerAddress` (256) conexões esperando o CONNECT, e `ConnectTimeout` (30 s)
fecha a que não se autentica. 0 desliga cada um.

### Por código

```pascal
RALMQTTBroker1.Publish('avisos/geral', 'manutencao as 22h', mqQoS1, True);
RALMQTTBroker1.Clients(ListBox1.Items);          // quem esta conectado
RALMQTTBroker1.DisconnectClient('sensor-12');
```

Eventos: `OnConnect` (aceitar ou recusar), `OnDisconnect`, `OnPublish` (recusar ou
descartar uma publicação), `OnSubscribe` (baixar o QoS ou recusar), `OnMessage` (só
olhar o que passa).

## Desempenho

`2.0 🚧` Medido em 17/11/2026 numa máquina de 12 núcleos (Linux, FPC), mensagens de 64 bytes,
com o padrão de `Threads` (uma por processador) e os clientes no mesmo computador:

| cenário | vazão |
|---|---|
| um publicador, um assinante, QoS 0 | 210 mil mensagens/s |
| um publicador, um assinante, QoS 1 | 69 mil mensagens/s |
| uma publicação para 100 assinantes | 2 milhões de entregas/s |
| 100 pares publicador/assinante | 140 mil mensagens/s |
| 10 000 clientes conectam e assinam | menos de 1 s, cerca de 16 KB de memória cada |

Cada mensagem é codificada uma vez e escrita direto na saída de cada assinante, e uma thread
acorda as outras uma vez por passada, não uma vez por mensagem. Com `Threads := 1` o mesmo
teste dá mais no QoS 1 (115 mil/s) e no fan-out (2,9 milhões/s): com mensagens pequenas e
clientes na mesma máquina, passar a mensagem de uma thread a outra custa mais do que o
paralelismo rende. Com clientes de verdade na rede, TLS ou WebSocket, meça os dois.
O custo de rotear não cresce com o que o broker guarda: a árvore de assinaturas (e a
de retidas) acha cada nível por hash e é percorrida sem recursão, o tópico é
dividido uma vez para as permissões de todos os assinantes, assinaturas sobrepostas de
uma sessão viram uma cópia só sem procurar entre os alvos, e um PUBACK acha a sua
mensagem pelo identificador. Medido: 5000 sessões com duas assinaturas sobrepostas,
de 26,4 ms para 0,75 ms por mensagem; um SUBSCRIBE com 100 000 retidas, de 46,5 ms
para 0,04 ms; 1000 sessões persistentes fora do ar, de 13,1 ms para 0,5 ms por
mensagem QoS 1, com o diário quatro vezes menor.

Uma sessão limpa (`CleanStart` sem `SessionExpiry`, ou Clean Session no 3.1.1) não é gravada
no diário: só as sessões que sobrevivem à conexão vão para o disco.

### Limites

Um broker exposto a clientes que não controla precisa de teto para tudo o que um
cliente faz crescer. Todos já vêm ligados, com valores folgados, e 0 desliga:

| limite | padrão | passou dele |
|---|---|---|
| `MaxOutboxSize` | 16 MB por conexão | as mensagens do próprio broker (QoS 0, a fila, um PUBREL de novo) ocupam no máximo a metade: passou disso, QoS 0 é descartado (contado em `Statistic(RALMQTTStatDropped)`) e QoS 1 e 2 esperam na fila da sessão até o cliente ler até um quarto. A outra metade é das respostas (PUBACK, PINGRESP): quem manda pacotes sem ler e passa dela recebe DISCONNECT 0x97 (Quota exceeded; no 3.1.1 a conexão só fecha). Uma fila QoS 1 maior que o limite não derruba quem lê |
| `MaxSessions` | 100 000 | o CONNECT que precisa de mais uma sessão recebe 0x97 (3.1.1: Server unavailable; MQTT-SN 1.2: Congestion) |
| `MaxSessionsPerUser` | 10 000 | idem; clientes anônimos contam como um usuário só. Uma frota que usa uma credencial só precisa subir este número. Reivindicar uma sessão de um diário antigo (sem usuário) conta como abrir uma |
| `MaxSubscriptions` | 10 000 por sessão | o filtro a mais recebe 0x97 no SUBACK (3.1.1: Failure); repetir um filtro que já existe não conta |
| `MaxRetainedMessages` | 100 000 | o PUBLISH retido a mais recebe 0x97 (o 3.1.1 fecha, como em toda recusa de PUBLISH); um will retido a mais é entregue e não fica guardado; o `Publish` da aplicação levanta |
| `MaxRetainedSize` | 1 GB (tópicos e conteúdos) | idem |
| `MaxTopicLevels` | 256 níveis | tópico ou filtro com mais níveis é inválido (0x90, 0x8F) |
| `MaxSessionExpiry` | 7 dias | a sessão expira; o cliente 5.0 que pede mais fica sabendo no CONNACK |

Antes da 2.0 a sessão de um cliente 3.1.1 sem Clean Session (e a de um MQTT-SN 1.2)
nunca expirava; agora ela dura `MaxSessionExpiry`. Para o comportamento antigo,
`MaxSessionExpiry := 0`.

### O diário

Com `SessionStore = mskFile` o broker grava num arquivo (`<Name>-<Port>.broker` em
`DataFolder`) as sessões que sobrevivem à conexão, com o usuário, as assinaturas, os
identificadores de QoS 2 recebidos e ainda sem PUBREL, as mensagens na fila ou em voo e
as retidas. Uma mensagem para muitas sessões é gravada uma vez só, e cada sessão
aponta para ela. Com `SyncWrites` (o padrão) o que um PUBACK, PUBREC ou PUBCOMP
confirma está no disco antes da resposta. Sob o lock do broker o diário só sela os
registros na memória; fora dele uma gravação e um fsync servem todas as conexões que
esperam (*group commit*), então o disco não segura o broker inteiro. QoS 0 e o resto
chegam ao arquivo dentro do segundo do timer. `MaxSessionExpiry` vale também para as
sessões que o diário guardou (as 3.1.1 "para sempre", as de versão anterior).

O arquivo cresce até quatro vezes o que a última compactação deixou; aí uma thread
própria reescreve o estado vivo em `<arquivo>.new` sem segurar o broker, e uma gravação
seguinte troca os dois arquivos de uma vez. Uma queda ou uma falha no meio deixa sempre
um diário inteiro. O formato é o `RALMQB02`; um diário `01` de uma versão anterior é
lido e regravado no formato novo (que uma versão anterior recusa, em vez de ler errado).

## Vindo da 1.x

O que uma aplicação da 1.x precisa mudar:

- cliente sem autenticação é o usuário vazio: regras escritas para o nome declarado
  deixam de casar, `%u` não vale e todos dividem o `MaxSessionsPerUser` e os `ClientID`.
  Use um autenticador, `Users`, ou um `OnConnect` que aceita o cliente;
- MQTT-SN 1.2 não leva credencial: com `AllowAnonymous` False (o padrão) é recusado.
  Ligue `AllowAnonymous` ou use 2.0 com PLAIN ou SCRAM. O QoS -1 só publica com um
  `QoSMinusOneUser` que as `Permissions` deixam, ou com `AllowAnonymous`;
- a [ponte REST](mqtt-rest) sem autenticador no servidor HTTP é um cliente anônimo: 403
  se o broker não aceita anônimos;
- os nomes de `Users` diferenciam maiúsculas;
- uma extensão chama `AttachSession` com o usuário que provou (`''` para anônimo) e tem
  a sobrecarga com `AReasonCode`.

Os limites que nasceram ligados estão em [Limites](#limites); a lista completa do que
mudou, em [Migrar para a 2.0](migrar-para-2.0).

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| todo cliente recebe "Not authorized" | `AllowAnonymous` False e ninguém cadastrado | `Users`, um autenticador ou `AllowAnonymous := True` (só em teste) |
| `TLSPort` não abre | `SSL.Enabled` desligado ou certificado faltando | **Testar portas** diz qual |
| a porta não abre | outro programa (um Mosquitto?) já a usa | **Testar portas**; troque `Port` |
| mensagens somem depois de reiniciar | `SessionStore = mskMemory` | `mskFile` |
| um cliente derruba o outro | os dois usam o mesmo `ClientID`, com o mesmo usuário | o MQTT só deixa um por identificador: dê um a cada um |
| um cliente recebe "Client Identifier not valid" (0x85) | o `ClientID` é de uma sessão de outro usuário | dê um identificador a cada usuário, ou limpe a sessão com o usuário dono |
| um cliente recebe "Bad user name or password" com a senha certa | o `UserName` não é o usuário que a senha ou o token provou (ex.: token de `sensor1` com UserName `admin`), ou difere só em maiúsculas de `Users` | mande o nome provado, ou não mande `UserName` com token |
| regras por usuário pararam de valer sem autenticação | sem autenticador, `Users` nem `OnConnect`, o usuário é vazio | ligue `Users` ou um autenticador, ou um `OnConnect` que aceita o cliente (o `UserName` declarado vira o usuário) |
| um cliente recebe "Quota exceeded" (0x97) no CONNECT | `MaxSessions` ou `MaxSessionsPerUser` cheios (sessões persistentes que ninguém retoma) | suba o limite, ou diminua `MaxSessionExpiry` para elas expirarem antes |
| um cliente lento perde mensagens QoS 0 | ele não lê e passou de `MaxOutboxSize` | QoS 1 para o que não pode perder, ou suba `MaxOutboxSize` |
| um cliente cai com 0x97 sem ter lido pouco | ele manda pacotes sem ler as respostas e passou da metade de `MaxOutboxSize` que é das respostas | leia as respostas, ou suba `MaxOutboxSize` |
| a sessão 3.1.1 sumiu depois de uma semana | `MaxSessionExpiry` (7 dias) | suba, ou 0 para nunca expirar |

## Veja também

- [MQTT](mqtt) 🚧
- [Segurança no MQTT](mqtt-seguranca) 🚧
- [Ponte REST](mqtt-rest) 🚧
- [Plugins](plugins) 🚧

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTBrokerExample`: um broker MQTT 3.1.1/5.0 ([`Delphi/Console/MQTTBrokerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTBrokerExample) e [`Lazarus/Console/MQTTBrokerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTBrokerExample)).
