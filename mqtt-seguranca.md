[Home](home) \> [MQTT](mqtt) \> Segurança no MQTT
# Segurança no MQTT

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** TLS para ninguém ler o caminho, um certificado que o cliente confere,
e uma identificação do cliente que o broker aceita - cada nuvem pede uma.

**Você vai precisar:** a OpenSSL 1.1 ou 3 ao lado do executável
([dependências](guia_dependencias)).

## O cliente confere o broker

A regra é a do [cliente HTTP](https-cliente-ral): o evento `OnValidateServerCert`
decide; sem ele, um pin de `SSL.Pins` que valha para aquele endereço; sem pin, a
OpenSSL (cadeia e nome). Para um broker com certificado autoassinado, ponha em
`SSL.Pins` a impressão digital SHA-256 dele. `SSL.CAFile` aceita uma autoridade sua.
Certificado do cliente (TLS mútuo): `SSL.CertFile` e `SSL.KeyFile`.
`SSL.ResumeSession` (ligado por padrão) retoma a sessão TLS da conexão anterior ao mesmo
broker: uma reconexão não paga o handshake inteiro, e o certificado é conferido de novo.
Um redirecionamento (`FollowRedirect`) nunca sai do TLS ([cliente](cliente-mqtt)).

## O cliente se identifica

| broker | componente |
|---|---|
| usuário e senha (Mosquitto, o do RAL) | `UserName`/`Password` ou `TRALMQTTBasicAuth` |
| SCRAM (MQTT 5.0) | `TRALMQTTSCRAMAuth` (`Mechanism`: SHA-1, SHA-256, SHA-512) |
| token de um servidor de login (JWT, OAuth2) | `TRALMQTTNetTokenAuth` com um `TRALClientJWTAuth` ou `TRALClientOAuth2` em `Source` |
| JWT assinado pelo próprio aparelho (nuvens de IoT) | `TRALMQTTSelfTokenAuth` |
| assinatura de acesso compartilhado (Azure IoT Hub, Event Grid) | `TRALMQTTSASAuth` |
| outro método de autenticação do 5.0 | `TRALMQTTCustomAuth` (`Method` e eventos) |

Ligue o componente em `Authentication` do cliente. Os que usam token renovam antes de
vencer.

## O broker

- TLS: `SSL.Enabled`, `SSL.CertFile`, `SSL.KeyFile` (ou `CertPEM`/`KeyPEM`); exigir
  certificado do cliente: `SSL.RequireClientCert` com `SSL.CAFile`. Um certificado
  autoassinado sai do [certificado automático](certificado-automatico).
- Quem entra: `Users`, `AuthMethods` (SCRAM) ou os autenticadores do RAL ligados ao
  broker, como a qualquer servidor; com `PasswordIsToken` a senha vai a eles como
  token (`TRALServerJWTAuth`). No SCRAM, um usuário que não existe recebe sempre o
  mesmo sal, como um real: a resposta não entrega quem existe.
- Os plugins de segurança do servidor (lista branca e negra, força bruta, inundação)
  julgam cada conexão quando ela é aceita e cada CONNECT ([segurança](seguranca)); a
  senha errada contra `Users` e o SCRAM recusado contam na força bruta como a de um
  autenticador.
- O usuário das permissões é o que a autenticação provou, e o `ClientID` é dele
  ([broker](broker-mqtt)).
- `Permissions` limita o que cada um lê e escreve ([broker](broker-mqtt)).
- O gateway MQTT-SN julga o CONNECT dos aparelhos do mesmo jeito (1.2 é anônimo; 2.0
  entra por `PLAIN` ou SCRAM), e o QoS -1 como o usuário `QoSMinusOneUser`
  ([MQTT-SN](mqtt-sn)). A porta UDP comum (`Port`) não prova a origem: senha PLAIN
  errada ali não conta na força bruta (um datagrama forjado bloquearia o endereço que
  ele cita), então a força bruta não protege o PLAIN na porta comum. Para login com
  senha use a `DTLSPort` (o cookie prova a origem e a força bruta conta) ou SCRAM, e
  ponha `Port` 0 onde só DTLS deve valer.
- A [ponte REST](mqtt-rest) sem autenticador no servidor HTTP é anônima, como um
  cliente MQTT sem credencial.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "certificate" ao conectar | autoassinado, ou o nome não bate | pin em `SSL.Pins`, ou `SSL.CAFile` |
| "Every SSL.Pins line must end in the SHA-256" | pin em outro formato | 64 dígitos hexadecimais, com ou sem `:` |
| SCRAM recusado no 3.1.1 | autenticação estendida é do 5.0 | `ProtocolVersion := mv50` |
| SCRAM falha com um broker de terceiros (`2.0 🚧`) | o broker pede menos de 4096 iterações (ou mais de 1 milhão), e o cliente recusa: com poucas, a senha se adivinha fora do ar | suba as iterações no broker; `TRALSCRAMClient.MinIterations` e `MaxIterations` mudam o intervalo |

## Veja também

- [Cliente MQTT](cliente-mqtt) 🚧
- [Broker MQTT](broker-mqtt) 🚧
- [Autenticação](autenticacao)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTAuthExample`: login Basic e SCRAM no broker ([`Delphi/Console/MQTTAuthExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTAuthExample) e [`Lazarus/Console/MQTTAuthExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTAuthExample)).
