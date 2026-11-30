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
   (`WebSocketTLS` para wss, caminho em `WebSocketPath`).
3. Quem pode entrar: `AllowAnonymous` é False, como no Mosquitto 2. Ou liste
   `Users` (`nome=senha`, uma por linha), ou ligue um autenticador do RAL
   ([autenticação](autenticacao)) ao broker como a qualquer servidor, ou decida em
   `OnConnect`.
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
| limites | `MaxConnections`, `MaxPacketSize`, `MaxQueuedMessages`, `MaxSessionExpiry`, `MaximumQoS` |
| clientes MQTT-SN | um `TRALMQTTSNGateway` ligado ao broker ([MQTT-SN](mqtt-sn)) |
| HTTP | um `TRALMQTTRestModule` num servidor RAL ([ponte REST](mqtt-rest)) |

### Permissões

Cada item de `Permissions` tem `User`, `ClientID`, `TopicFilter`, `Access`
(leitura, escrita ou as duas) e `Allow`. O primeiro item que casa decide. Sem nenhum
item, tudo é permitido; com itens, o que nenhum casa é recusado. No filtro, `%u` é o
usuário e `%c` o identificador do cliente: `casa/%u/#` dá a cada um a sua pasta.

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

Uma sessão limpa (`CleanStart` sem `SessionExpiry`, ou Clean Session no 3.1.1) não é gravada
no diário: só as sessões que sobrevivem à conexão vão para o disco.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| todo cliente recebe "Not authorized" | `AllowAnonymous` False e ninguém cadastrado | `Users`, um autenticador ou `AllowAnonymous := True` (só em teste) |
| `TLSPort` não abre | `SSL.Enabled` desligado ou certificado faltando | **Testar portas** diz qual |
| a porta não abre | outro programa (um Mosquitto?) já a usa | **Testar portas**; troque `Port` |
| mensagens somem depois de reiniciar | `SessionStore = mskMemory` | `mskFile` |
| um cliente derruba o outro | os dois usam o mesmo `ClientID` | o MQTT só deixa um por identificador: dê um a cada um |

## Veja também

- [MQTT](mqtt) 🚧
- [Segurança no MQTT](mqtt-seguranca) 🚧
- [Ponte REST](mqtt-rest) 🚧
- [Plugins](plugins) 🚧

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTBrokerExample`: um broker MQTT 3.1.1/5.0 ([`Delphi/Console/MQTTBrokerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTBrokerExample) e [`Lazarus/Console/MQTTBrokerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTBrokerExample)).
