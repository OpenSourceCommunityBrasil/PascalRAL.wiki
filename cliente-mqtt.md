[Home](home) \> [MQTT](mqtt) \> Cliente MQTT
# Cliente MQTT

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: iniciante

**Em uma frase:** o `TRALMQTTClient` conecta a qualquer broker MQTT, assina tópicos e
publica mensagens, configurado no Object Inspector.

**Você vai precisar:** o pacote `RALModuleMQTTPackage`; para `mqtts://` e `wss://`, a
OpenSSL ao lado do executável.

## Na IDE, sem código

1. Coloque um `TRALMQTTClient` (paleta **RAL - Client**).
2. Em `BrokerURL`, o endereço do broker: `mqtt://test.mosquitto.org:1883`,
   `mqtts://meu-broker:8883` ou `ws://meu-broker:8080/mqtt`.
3. Clique com o botão direito no componente e escolha **Testar conexão**: aparece a
   versão aceita e o que o broker anunciou, ou o motivo da falha. O componente em si
   não é conectado pela IDE.
4. Em `Subscriptions`, adicione um item por filtro (`casa/#`), com o `QoS`.
   - Para ver o que chega sem código: ligue `MessagesControl` do item a um `TMemo`,
     `TListBox` ou `TComboBox` do formulário. `MessagesFormat` escolhe só o conteúdo,
     `tópico=conteúdo` ou com a hora; `MessagesMaxCount` (1000) limita a lista.
5. Em `Publications`, adicione as mensagens que o programa manda (`Name`, `Topic`,
   `Payload`, `QoS`, `Retain`). Num `TActionList`, crie uma ação `TRALMQTTPublish`,
   ligue `Client` e escolha a publicação em `Publication`; ligue a ação a um botão.
6. `Active := True` conecta ao abrir o formulário. Ou use as ações `TRALMQTTConnect` e
   `TRALMQTTDisconnect`. As ações existem no Lazarus e no Delphi XE3 ou mais novo.

Quer as mensagens num grid? Instale o `RALModuleMQTTDBPackage` e o `RALModuleMQTTDBDsgn`,
coloque um `TRALMQTTDataSetLink` (paleta **RAL - Client Plugins**), ligue `Client`, `DataSet` (um
memtable com campos `Topic`, `Payload`, `QoS`, `Retain`, `Received`, os que quiser) e, se
quiser só um filtro, `Subscription`: o Object Inspector lista os filtros das
`Subscriptions` do cliente, e aceita qualquer outro digitado. `MaxRows` (1000) limita as
linhas.

## Por código

```pascal
procedure TForm1.FormCreate(Sender: TObject);
begin
  RALMQTTClient1.BrokerURL := 'mqtt://localhost:1883';
  RALMQTTClient1.Subscriptions.Add('casa/#', mqQoS1);
  RALMQTTClient1.OnMessage := Chegou;
  RALMQTTClient1.Connect;   // espera o CONNACK; levanta ERALMQTTError se falhar
  RALMQTTClient1.Publish('casa/sala/luz', 'ligada', mqQoS1, True);
end;

procedure TForm1.Chegou(Sender: TObject; AMessage: TRALMQTTMessage);
begin
  Memo1.Lines.Add(AMessage.Topic + ' = ' + AMessage.AsString);
end;
```

- `Publish` não espera: QoS 0 sai na hora; QoS 1 e 2 são gravados antes e enviados; o
  fim de cada um chega em `OnPublished`. `PublishWait` espera a confirmação.
- Há sobrecargas de `Publish` com `TBytes` e `TStream`; a mensagem recebida tem
  `AsString`, `AsBytes`, `AsStream`, `AsJSON` e `SaveToFile`.
- `Mode`: `cmPublisher` (não assina), `cmSubscriber` (recusa publicar) ou `cmBoth`.
- Os eventos rodam na thread principal (`SynchronizeEvents`); num programa de console,
  na thread do cliente. Enquanto `MaxPendingMessages` (10000) eventos e mensagens
  esperam a thread principal, uma mensagem QoS 0 nova é descartada (contada em
  `DroppedMessages`); QoS 1 e 2 nunca: a confirmação espera o tratador (com `AckMode`
  `amOnReceipt` também), e o broker segura o resto. 0 tira o limite.

## Quando a conexão cai

`AutoReconnect` (ligado) tenta de novo com espera crescente entre `MinDelay` e
`MaxDelay`; `MaxAttempts` 0 é sem limite. Com `CleanStart` False e `SessionExpiry` (um
dia, por padrão), o broker guarda as assinaturas e as mensagens enquanto você está
fora, e o cliente guarda as que você mandou e não foram confirmadas (`SessionStore`:
arquivo em `SessionFolder`, ou memória). O que você publica desconectado espera na
fila (`OfflineQueueSize`).

Com `FollowRedirect`, o cliente vai ao broker que um CONNACK ou DISCONNECT 0x9C/0x9D
indica (5.0). De uma conexão TLS ele só segue para outra TLS: um `mqtt://` ou `ws://`
indicado não é seguido (a senha iria em claro) e vale a lista de brokers; um
`host:porta` sem esquema continua em TLS.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "Not authorized" / "Bad user name or password" | o broker exige usuário | `UserName`/`Password` ou um componente de autenticação ([segurança](mqtt-seguranca)) |
| conecta em 3.1.1 e não em 5.0 | broker antigo | deixe `VersionFallback` ligado, ou `ProtocolVersion := mv311` |
| `mqtts://` falha com erro de certificado | certificado autoassinado ou de outro nome | `SSL.Pins` com a impressão digital, ou `SSL.CAFile` ([segurança](mqtt-seguranca)) |
| mensagens repetidas com QoS 1 | é o que QoS 1 promete ("pelo menos uma vez") | QoS 2, ou trate o repetido ([rede ruim](mqtt-confiabilidade)) |
| `Publish` levanta em `cmSubscriber` | o `Mode` proíbe | `cmBoth` |

## Veja também

- [MQTT](mqtt) 🚧
- [Broker MQTT](broker-mqtt) 🚧
- [Segurança no MQTT](mqtt-seguranca) 🚧
- [Rede ruim](mqtt-confiabilidade) 🚧

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MQTTClientExample`: conectar, assinar, publicar e receber ([`Delphi/Console/MQTTClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MQTTClientExample) e [`Lazarus/Console/MQTTClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MQTTClientExample)).
- `MQTTActions`: ações do cliente ligadas a botões no designer ([`Delphi/VCL/MQTTActions`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/MQTTActions) e [`Lazarus/LCL/MQTTActions`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/MQTTActions)).
- `MQTTDataSet`: cada mensagem recebida vira uma linha de dataset ([`Delphi/VCL/MQTTDataSet`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/MQTTDataSet) e [`Lazarus/LCL/MQTTDataSet`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/MQTTDataSet)).
