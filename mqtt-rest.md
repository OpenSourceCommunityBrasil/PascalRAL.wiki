[Home](home) \> [MQTT](mqtt) \> Ponte REST
# Ponte REST do MQTT

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: iniciante

**Em uma frase:** o `TRALMQTTRestModule` deixa qualquer programa que fala HTTP
publicar no broker do RAL e consultá-lo, pelas rotas de um servidor RAL comum.

**Você vai precisar:** um servidor RAL de qualquer motor e um `TRALMQTTBroker`.

## Na IDE

1. Coloque um `TRALMQTTRestModule` (paleta **RAL - Modules**), ligue `Server` ao
   servidor HTTP e `Broker` ao broker.
2. `Domain` é o começo das rotas (`/mqtt`).

| rota | faz |
|---|---|
| `POST /mqtt/publish/<tópico>` | publica o corpo; `qos` e `retain` na query (ou nos cabeçalhos `X-MQTT-QoS`, `X-MQTT-Retain`); responde 204; tópico `$` é 403 |
| `GET /mqtt/retained/<tópico>` | a mensagem retida do tópico, ou 404; o `Content-Type` é o do publicador só para JSON, texto puro, octet-stream, PNG e JPEG, senão `application/octet-stream`; o original vai em `X-MQTT-Content-Type`, sempre com `X-Content-Type-Options: nosniff` |
| `GET /mqtt/clients` | os clientes conectados, em JSON |
| `GET /mqtt/stats` | os contadores do broker, em JSON |

```pascal
RALClient1.Request.Params.AddParam('ral_body', 'ligada', rpkBODY);
RALClient1.Post('/mqtt/publish/sala/luz?qos=1&retain=true', vResposta);
```

Os plugins e a autenticação do servidor valem para essas rotas, e o tópico passa pelas
`Permissions` do broker com o usuário que um autenticador do servidor aceitou (o nome
do Basic ou o `sub` do token); sem autenticador, o usuário é vazio - um `Authorization`
que ninguém conferiu não é usuário de ninguém. Sem autenticador no servidor HTTP, o
cliente é anônimo e só publica ou lê onde o broker aceita anônimos (`AllowAnonymous`,
sem autenticador no broker); senão, 403. O tipo do retido é escolha de qualquer
cliente que publica naquele tópico, e a resposta sai da origem do servidor HTTP: por
isso só tipos que o navegador não roda como página passam.

## Erros comuns

| resposta | causa |
|---|---|
| 400 | tópico com `+` ou `#`, com mais níveis que `MaxTopicLevels`, ou `qos` fora de 0 a 2 |
| 403 | as `Permissions` do broker não deixam esse usuário nesse tópico, o tópico começa com `$` (é do broker), ou o cliente é anônimo e o broker não aceita anônimos |
| 507 | retido além de `MaxRetainedMessages` ou `MaxRetainedSize` do broker (Insufficient Storage) |
| 503 | o módulo está sem `Broker` |

## Veja também

- [Broker MQTT](broker-mqtt) 🚧
- [Rotas](rotas)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTRestExample`: publicar por HTTP (ponte REST) ([`Delphi/Console/MQTTRestExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTRestExample) e [`Lazarus/Console/MQTTRestExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTRestExample)).
