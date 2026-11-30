[Home](home) \> [MQTT](mqtt) \> MQTT-SN
# MQTT-SN

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.
> O MQTT-SN 2.0 é um **rascunho** da OASIS: pode mudar até ser publicado.

> Nível: intermediário

**Em uma frase:** o MQTT-SN é o MQTT para UDP e redes de sensores: pacotes menores,
tópicos trocados por números e aparelhos que dormem; o `TRALMQTTSNClient` fala com
qualquer gateway, e o `TRALMQTTSNGateway` põe esses aparelhos dentro do broker do RAL.

**Você vai precisar:** o pacote `RALModuleMQTTPackage`; para DTLS, a OpenSSL.

## O gateway, na IDE

1. Com um `TRALMQTTBroker` no formulário, coloque um `TRALMQTTSNGateway` (paleta
   **RAL - Server**) e ligue `Broker`.
2. `Port` é a porta UDP (1884). `DTLSPort` abre UDP com DTLS, com o certificado do
   broker. O gateway responde `HelloVerifyRequest` até o ClientHello voltar com o
   cookie do endereço, e não guarda nada antes disso: uma origem forjada recebe poucos
   bytes, não a cadeia de certificados. Com o cookie de volta, o endereço passa pelas
   listas do servidor (lista negra, inundação) antes de o gateway guardar qualquer
   coisa dele, como no UDP simples.
3. `Versions` diz quais versões aceita (1.2 e 2.0, juntas). `PredefinedTopics`
   lista os tópicos conhecidos dos dois lados (`7=casa/porta`).
4. Ligue o broker: o gateway sobe com ele.

Cada aparelho MQTT-SN vira uma sessão do próprio broker: um cliente MQTT que assina
`casa/#` recebe o que o aparelho publica, e o contrário.

## Quem pode conectar

O CONNECT de um aparelho é julgado como o de um cliente MQTT por TCP: os plugins e
autenticadores ligados ao broker, `Users`, `AllowAnonymous` e o `OnConnect` (com
`Listener` `udp` ou `dtls`). A sessão fica com o usuário que a autenticação provou, e
as `Permissions` julgam esse usuário.

- **MQTT-SN 1.2** não tem usuário nem senha no protocolo: o aparelho é **anônimo** e só
  entra com `AllowAnonymous` ligado no broker (e sem autenticador). Para separar quem
  entra por UDP, use o `OnConnect` (o `Listener` diz por onde veio) e `Permissions`
  para o usuário `''`.
- **MQTT-SN 2.0** se autentica pelo método `PLAIN` (RFC 4616: usuário e senha, ou um
  token, julgados como os de um CONNECT) ou por SCRAM (`AuthMethods` do broker). No
  `TRALMQTTSNClient`, ligue em `Authentication` um `TRALMQTTBasicAuth` (vai como
  `PLAIN`) ou um `TRALMQTTSCRAMAuth`.
- O `ClientID` é de quem o usou primeiro: outro usuário não o toma. Quando o mesmo
  usuário conecta com esse `ClientID` de outro endereço (ou por TCP), o aparelho antigo
  recebe DISCONNECT (no 2.0, com o código 0x8E, sessão tomada).
- A porta UDP comum (`Port`) não prova a origem: senha PLAIN errada ali não conta na
  força bruta (um datagrama forjado bloquearia o endereço que ele cita), então a força
  bruta não protege o PLAIN na porta comum. Para login com senha use a `DTLSPort` (o
  cookie prova a origem e a força bruta conta) ou SCRAM, e ponha `Port` 0 onde só DTLS
  deve valer.
- O QoS -1 é julgado só pelas listas de endereços do servidor (lista branca e negra),
  nunca pela inundação nem pelo rate limit.
- Um CONNECT recusado não guarda registro no gateway: CONNECTs forjados não ocupam o
  lugar de clientes novos.
- Uma sessão MQTT-SN que um cliente TCP assume é liberada; o que uma conexão TCP tinha
  em voo chega ao cliente MQTT-SN que retoma a sessão.
- Limites: `MaxClients` (1000) aparelhos conectados, e até outro tanto de registros de
  endereços ainda conectando; `MaxTopics` (1000) ids de tópico por aparelho em uma
  sessão (passou, o REGISTER recebe "congestionamento"); a fila de cada aparelho
  obedece ao `MaxQueuedMessages` do broker, como a de um cliente TCP, e a sessão conta
  nos limites do broker (`MaxSessions`, `MaxSessionsPerUser`; dura até
  `MaxSessionExpiry`, 7 dias, também no 1.2) ([broker](broker-mqtt)).

## O cliente

```pascal
RALMQTTSNClient1.Host := '192.168.0.10';
RALMQTTSNClient1.SNVersion := sv12;
RALMQTTSNClient1.Connect;
RALMQTTSNClient1.Subscribe('casa/porta', mqQoS1);
RALMQTTSNClient1.Publish('casa/sensor/1', '23.5', mqQoS1);
```

- Sem `Host` e com `GatewayDiscovery`, o cliente procura o gateway pela rede.
- QoS -1: `PublishMinusOne` publica sem conexão, num tópico predefinido ou de dois
  caracteres (no 2.0, também por nome). Como nada prova quem mandou (a origem de um
  datagrama UDP se forja), o gateway passa o endereço pelas listas do servidor e o
  broker julga a publicação como o usuário `QoSMinusOneUser` do gateway: vazio é
  anônimo e só publica com `AllowAnonymous`; com um nome, valem as `Permissions` desse
  usuário. Nunca em tópicos `$`.
- Dormir: `Sleep_(segundos)` avisa o gateway, que guarda as mensagens; `Wake` busca o
  que chegou e o cliente volta a dormir.
- Um pedido por vez, como o padrão manda; cada um é reenviado a cada
  `RetryInterval` até `RetryCount` vezes.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "No MQTT-SN gateway answered" | a busca não achou ninguém | informe `Host` e `Port` |
| QoS -1 não chega | tópico que não é predefinido nem de dois caracteres (1.2) | `PredefinedTopics` iguais no cliente e no gateway |
| o aparelho some depois de dormir | dormiu mais que o combinado | o gateway espera 1,5 vez o tempo de `Sleep_`; acorde antes |
| CONNECT recusado ("not supported" no 1.2, 0x87 no 2.0) | o broker não aceita anônimos | `AllowAnonymous` no broker (1.2), ou usuário e senha por `PLAIN` / SCRAM (2.0) |
| QoS -1 não chega (tópico certo) | `QoSMinusOneUser` vazio sem `AllowAnonymous`, ou as `Permissions` desse usuário | dê um usuário ao QoS -1 e uma regra de escrita para ele |
| o aparelho recebe DISCONNECT 0x8E | outro cliente do mesmo usuário conectou com o mesmo `ClientID` | um `ClientID` por aparelho |
| REGISTER recusado por congestionamento | o aparelho passou de `MaxTopics` ids na sessão | aumente `MaxTopics`, ou reconecte com sessão limpa |

## Veja também

- [MQTT](mqtt) 🚧
- [Broker MQTT](broker-mqtt) 🚧
- [Rede ruim](mqtt-confiabilidade) 🚧

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTSNGatewayExample`: gateway MQTT-SN (UDP) na frente do broker ([`Delphi/Console/MQTTSNGatewayExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTSNGatewayExample) e [`Lazarus/Console/MQTTSNGatewayExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTSNGatewayExample)).
- `MQTTSNClientExample`: cliente MQTT-SN: registrar tópico e publicar ([`Delphi/Console/MQTTSNClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTSNClientExample) e [`Lazarus/Console/MQTTSNClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTSNClientExample)).
