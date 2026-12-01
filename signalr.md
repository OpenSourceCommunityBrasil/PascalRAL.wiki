[Home](home) \> SignalR 🚧
# SignalR: os clientes da Microsoft num servidor RAL

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** o `TRALSignalRModule` fala o protocolo do ASP.NET Core SignalR, então
os clientes oficiais (`@microsoft/signalr` no navegador e no Node,
`Microsoft.AspNetCore.SignalR.Client` no .NET) conectam num servidor RAL, chamam os
métodos dele e recebem as chamadas que o servidor faz.

**Você vai precisar:** os pacotes `RALModuleSignalRPackage` (componente
`TRALSignalRModule`, paleta `RAL - Modules`), `RALModuleWebSocketPackage` e
`RALNetPackage`, e um motor com WebSocket (Indy, fpHTTP, mORMot2 `smThreads`/`smAsync`;
ver [WebSocket](websocket)).

## O servidor

```pascal
uses RALSignalR;

Hub := TRALSignalRModule.Create(Self);
Hub.Path := '/chat';
Hub.Methods.AddMethod('SendMessage', SendMessage);
Hub.Methods.AddMethod('Echo', Echo);
Hub.Server := Servidor;

procedure TForm1.SendMessage(ACall: TRALSignalRCall);
begin
  // todos os clientes recebem ReceiveMessage(user, text)
  Hub.Send('ReceiveMessage', '[' + RALHubQuote(ACall.ArgAsString(0)) + ',' +
    RALHubQuote(ACall.ArgAsString(1)) + ']');
end;

procedure TForm1.Echo(ACall: TRALSignalRCall);
begin
  ACall.ReturnText('echo: ' + ACall.ArgAsString(0));   // o resultado do invoke
end;
```

## O cliente (JavaScript)

```js
const c = new signalR.HubConnectionBuilder().withUrl("/chat").build();
c.on("ReceiveMessage", (user, text) => console.log(user, text));
await c.start();
await c.invoke("SendMessage", "ana", "oi");
console.log(await c.invoke("Echo", "teste"));
```

No .NET é o mesmo: `HubConnectionBuilder().WithUrl(...)`, `On<string,string>(...)`,
`InvokeAsync<string>("Echo", "teste")`.

## O que o hub faz

| no cliente | no RAL |
|---|---|
| `invoke("M", ...)` | o método `M` de `Methods` (sem diferença de maiúsculas); `ReturnText`, `ReturnJSON` ou nada (void) |
| `send("M", ...)` (sem esperar) | o mesmo método; nada volta |
| `stream("M", ...)` | o método manda os itens com `ACall.SendItem` e termina ao sair |
| erro | `ACall.Fail('...')` chega como está; uma exceção chega como mensagem genérica (`DetailedErrors` mostra a dela) |
| `on("Evento", ...)` | `Hub.Send('Evento', '[args]')` para todos, `hsConnection` (um `ID`), `hsUser`, `hsGroup`; `SendOthers` para todos menos quem chamou |
| grupos | `Hub.Join(ACall.Connection, 'sala')`, `Hub.Leave(...)` |

- `OnConnect` e `OnDisconnect` avisam quando um cliente termina o handshake e quando sai.
- Só recebe chamadas quem já terminou o handshake.
- `KeepAliveInterval` (15 s) manda um ping a quem ficou esse tempo sem ouvir nada: os
  clientes desistem depois de 30 s de silêncio.
- `Send` e `SendOthers` só enfileiram: o registro sai montado uma vez para todos e
  ninguém espera. Um cliente que parou de ler e passou de `SocketRoute.MaxQueued`
  (4 MB) é fechado com 1008, sem atrasar os outros. Já a resposta a quem chamou
  (`ReturnText`, `ReturnJSON`, `SendItem`) espera espaço na fila dele até
  `SocketRoute.SendTimeout`: um `stream` não enche a memória de um cliente lento.
- `negotiate` (versões 0 e 1) entrega um token de uso único, válido por `TokenLifetime`
  (60 s). No máximo `MaxPendingTokens` (10000; `0` sem limite) esperam o WebSocket ao
  mesmo tempo: passado dele, sai o mais antigo. `AllowSkipNegotiation` (ligado) aceita o
  cliente com `skipNegotiation`.
- Ao parar o servidor, os clientes recebem o aviso de fechamento com `allowReconnect`: o
  `withAutomaticReconnect()` volta sozinho.

## O que não tem

Só o transporte WebSockets e só o protocolo JSON: nada de MessagePack, server-sent
events ou long polling (o cliente oficial usa WebSockets por padrão), nem stream do
cliente para o servidor, nem reconexão com estado. Num stream, um cancelamento só chega
depois que o método termina.

## Autenticação e `AccessTokenFromQuery`

Os plugins do servidor julgam o `negotiate` e o pedido do WebSocket como qualquer
pedido. Com o `accessTokenFactory`, o cliente manda o token no cabeçalho `Authorization`
do `negotiate`; mas o navegador não deixa mandar cabeçalho num WebSocket, então o
cliente oficial (JavaScript) manda o token na query da conexão: `?access_token=...`. Os
autenticadores do RAL não leem a query, de propósito, e por isso o módulo tem a
propriedade `AccessTokenFromQuery` (publicada, `False` por padrão).

```pascal
Hub.AccessTokenFromQuery := True;   // com um TRALServerJWTAuth (ou outro Bearer) no servidor
```

Ligada, um pedido à rota WebSocket do hub (`<Path>`, só ela) que chega **sem**
`Authorization` e **com** `access_token` na query passa a ter
`Authorization: Bearer <token>` antes da autenticação. Isso é feito na fase de validação
por um plugin interno do módulo, ligado ao servidor quando o módulo liga, com prioridade
acima da autenticação. Regras:

- Só a rota WebSocket do módulo: o `negotiate` (que leva o cabeçalho), as outras rotas do
  servidor e as de outros módulos continuam sem ler a query; um `?access_token=` ali dá
  401 como antes.
- Um cabeçalho `Authorization` que já veio vale mais que a query.
- O valor sai dos params do pedido, para não ir parar em log da aplicação.
- Alguns motores só leem a query depois da validação (Indy, Sagui, uniGUI): neles a
  propriedade não encontra o `access_token` e o pedido segue sem token. Nos demais
  (fpHTTP, Synopse, nghttp2, MsQuic, xsocket, AdvancedHTTP, in-process) funciona.

**Risco:** o token fica na URL, e a URL costuma ir para o log do proxy reverso, do
balanceador e do navegador. Ligue só se os clientes de navegador precisam disso, use
tokens de vida curta e limite o que o proxy registra (por exemplo, não logue a query do
caminho do hub). Desligada, a conexão com o token só na query recebe 401.

## Veja também

- [WebSocket](websocket) e [Hubs](hubs): o protocolo próprio do RAL, mais simples
- Exemplo: `SignalRExample` (Delphi e Lazarus), com uma página que usa o cliente oficial
