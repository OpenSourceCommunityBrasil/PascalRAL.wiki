[Home](home) \> Chatbot
# Chatbot

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** o módulo de chat do RAL liga a sua aplicação a aplicativos de
mensagem (Telegram, Discord, Slack, Teams, WhatsApp oficial, Messenger, Instagram e gateways de WhatsApp) com um robô só: as mensagens de todos os canais
chegam no mesmo formato, os comandos e as respostas são escritos uma vez, e o que um
canal não sabe mostrar vira texto.

**Você vai precisar:** RAL 2.0 com o pacote `RALModuleChatPackage` (e o
`RALModuleChatDsgn` para a IDE) e o pacote de cada canal, como o
`RALModuleChatTelegramPackage` ([Telegram](chatbot-telegram)). Para receber por webhook,
um servidor RAL acessível pela internet com HTTPS ([HTTPS](https)).

## Os componentes

| componente | paleta | para |
|---|---|---|
| `TRALChatBot` | RAL - Standalone | o robô: canais, comandos, eventos, sessões |
| `TRALChatWebhookModule` | RAL - Modules | recebe os webhooks dos canais em qualquer servidor RAL |
| `TRALChatStore` | RAL - Standalone | guarda as sessões das conversas num arquivo que sobrevive a queda de energia |
| `TRALChatTelegram` | RAL - Client Plugins | o canal do Telegram ([Telegram](chatbot-telegram)) |
| `TRALChatWhatsApp` | RAL - Client Plugins | o canal oficial do WhatsApp, a Cloud API da Meta ([WhatsApp e Meta](chatbot-whatsapp)) |
| `TRALChatMeta` | RAL - Client Plugins | Messenger e Instagram ([WhatsApp e Meta](chatbot-whatsapp)) |
| `TRALChatWhatsAppWeb` | RAL - Client Plugins | WhatsApp **sem API oficial**, como aparelho vinculado (viola os termos; [WhatsApp Web](chatbot-whatsapp-web)) |
| `TRALChatGateway` | RAL - Client Plugins | gateways REST: Evolution API, WPPConnect, Z-API ou outro ([gateways](chatbot-gateway)) |
| `TRALChatDiscord` | RAL - Client Plugins | o canal do Discord ([Discord](chatbot-discord)) |
| `TRALChatSlack` | RAL - Client Plugins | o canal do Slack ([Slack](chatbot-slack)) |
| `TRALChatTeams` | RAL - Client Plugins | o canal do Microsoft Teams ([Teams](chatbot-teams)) |
| `TRALChatFlow` | RAL - Standalone | conversa em etapas montada no Object Inspector ([conversa em etapas](chatbot-fluxo)) |
| `TRALChatDBStore` | RAL - Standalone | as sessões num banco, para várias instâncias ([conversa em etapas](chatbot-fluxo#sessões-no-banco)) |

## Montando

```pascal
uses RALChatMessage, RALChatChannel, RALChatBot, RALChatWebhook, RALChatTelegram;

  FBot := TRALChatBot.Create(Self);
  FBot.OnMessage := ChegouMensagem;
  FBot.OnCallback := EscolheuBotao;
  FBot.OnError := DeuErro;

  FTelegram := TRALChatTelegram.Create(Self);
  FTelegram.TokenSource := tsEnvironment;      // o token vem da variável de ambiente
  FTelegram.TokenName := 'TELEGRAM_TOKEN';
  FTelegram.Bot := FBot;
  FBot.Channels.Add.Channel := FTelegram;

  FWebhook := TRALChatWebhookModule.Create(Self);
  FWebhook.Bot := FBot;
  FWebhook.Server := FServidor;                // qualquer servidor RAL: rota /telegram
```

Cada canal ganha uma rota com o seu `ChannelName` (`/telegram`, por exemplo). Os
plugins do servidor (lista de endereços, limite de requisições) valem para ela como
para qualquer rota.

## Respondendo

```pascal
procedure TForm1.ChegouMensagem(Sender: TObject; AChannel: TRALChatChannel;
  AMessage: TRALChatMessage);
var
  vResp: TRALChatMessage;
begin
  if AMessage.Kind <> ckText then
    Exit;
  vResp := TRALChatMessage.Create;
  try
    vResp.Text := 'Quer ver o seu pedido?';
    vResp.AddButton('sim', 'Sim');
    vResp.AddButton('nao', 'Não');
    FBot.Reply(AMessage, vResp);               // o robô copia: a mensagem continua sua
  finally
    vResp.Free;
  end;
end;

procedure TForm1.EscolheuBotao(Sender: TObject; AChannel: TRALChatChannel;
  AMessage: TRALChatMessage);
begin
  if AMessage.CallbackData = 'sim' then
    FBot.Reply(AMessage, 'Pedido 1234: saiu para entrega.');
end;
```

- `Reply` responde na mesma conversa; `Send(canal, mensagem)` manda para qualquer
  conversa (`ChatId`); `SendWait` espera e devolve o id da mensagem enviada; `Edit`,
  `Delete` e `SendTyping` ("digitando...") onde o canal permite.
- Tudo que sai entra numa fila por canal, com novas tentativas e os limites de cada
  plataforma (`Rates` do canal: total, por conversa e por par). O resultado chega em
  `OnSent` ou, depois das tentativas, em `OnSendFailed`. A fila guarda no máximo
  `MaxQueued` mensagens esperando (100 000 por padrão, 0 tira o teto): passou disso,
  `Send`, `Reply` e `SendWait` levantam `ERALChatError` e a mensagem não entra. Uma
  plataforma que parou de responder não enche a memória do programa.
- A mensagem traz texto, botões (`Buttons`), teclado (`AddKeyboardRow`), listas,
  mídia (`Media`: imagem, áudio, vídeo, documento), localização, contato e
  `ReplyTo`. Com `Raw` (e `KeepRaw` no canal) você vê o que a plataforma mandou.

## Comandos

Em vez de um `if` grande no `OnMessage`, cadastre os comandos em `Commands` (pelo
editor da IDE ou no código):

```pascal
  vCmd := FBot.Commands.Add;
  vCmd.Name := 'inicio';
  vCmd.Match := cmmCommand;    // /start
  vCmd.Pattern := 'start';
  vCmd.OnExecute := ComandoInicio;

procedure TForm1.ComandoInicio(Sender: TObject; AChannel: TRALChatChannel;
  AMessage: TRALChatMessage; var AHandled: Boolean);
begin
  FBot.Reply(AMessage, 'Olá! Mande o número do pedido.');
end;
```

`Match` diz como o texto é comparado: comando com barra (`cmmCommand`), a palavra
inteira (`cmmKeyword`), começo (`cmmPrefix`), contém (`cmmContains`), expressão
regular (`cmmRegex`) ou o id de um botão (`cmmCallback`). `Channels` limita o comando a
alguns canais. Mensagem que nenhum comando pega vai para `OnMessage` (ou `OnCallback`).

## O que o canal não sabe mostrar

Nem todo canal tem botões, listas ou edição. `Supports(canal, ccButtons)` pergunta;
com `Fallback = cfDegrade` (o padrão) o robô transforma os botões numa lista numerada,
e a resposta "2" volta como se a pessoa tivesse clicado no segundo botão. Com `cfRaise`
o envio falha com `ERALChatError`.

O mesmo vale para o tamanho: botões além de `Capabilities.MaxButtons` e uma lista com mais
itens que `Capabilities.MaxListItems` também viram texto numerado, e "4" volta como o
quarto item. Cada canal traz o limite da plataforma: WhatsApp 10 linhas, Messenger e
Instagram 13 respostas rápidas, Discord 25 opções, Slack e Telegram 100. Uma enquete
(`ckPoll`) não entra nessa conta: as opções dela não viram números.

## Sessões

O robô guarda um estado por conversa (o passo de um cadastro, o carrinho):

```pascal
  FBot.Sessions.SetValue(AMessage.ChannelName, AMessage.ChatId, 'passo', 'cpf');
  vPasso := FBot.Sessions.GetValue(AMessage.ChannelName, AMessage.ChatId, 'passo');
```

- A sessão expira depois de `SessionTimeout` segundos sem mensagem (30 minutos).
- Sem nada configurado ela fica na memória. Com `PersistFile` (ou um `TRALChatStore`
  em `Store`) cada mudança é gravada no disco antes de seguir: reiniciar o programa
  no meio de uma conversa não perde o passo. A gravação vai ao disco fora do lock do
  store, uma só para todas as threads que esperam, e ler uma sessão nunca espera o
  disco; renovar o prazo da sessão a cada mensagem grava só o prazo.
- As chaves do store diferenciam maiúsculas de minúsculas, como os ids das plataformas
  (o `wamid` do WhatsApp, o `conversation.id` do Teams): dois ids que diferem só na caixa
  são duas conversas. Quem usa o `TRALChatStore` direto com chaves próprias precisa
  escrevê-las sempre na mesma caixa.

## O webhook

- O pedido é conferido pela assinatura ou pelo segredo do canal antes de qualquer
  outra coisa; o que não confere recebe 401 e não chega ao robô.
- A plataforma recebe 200 na hora e as mensagens vão para uma fila; `Workers` threads
  rodam os seus eventos, e as mensagens de uma mesma conversa chegam sempre em ordem.
  Os eventos rodam nessas threads, não na thread principal: para mexer na tela use
  `TThread.Queue`.
- Uma mensagem reenviada pela plataforma (a mesma `EventId` dentro de `DedupWindow`)
  não chega duas vezes.
- Fila cheia (`MaxQueue`) responde 503: a plataforma tenta de novo mais tarde.

## O token

O token do canal nunca aparece em log nem em mensagem de erro. Ele pode vir de três
lugares (`TokenSource`): da propriedade `Token` (fica no .dfm/.lfm: evite em
repositório), de uma variável de ambiente (`tsEnvironment`, com o nome em `TokenName`)
ou da primeira linha de um arquivo (`tsFile`).

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| o webhook responde 401 | segredo ou assinatura diferente do configurado na plataforma | confira o segredo do canal e registre o webhook de novo |
| "access violation" ao mexer num controle da tela no evento | o evento roda numa thread do módulo | use `TThread.Queue` |
| mensagem respondida duas vezes | duas instâncias do programa recebendo o mesmo canal | uma instância por canal, ou webhook em uma só |
| botões chegam como lista numerada | o canal não tem botões | é o `Fallback`; use `Supports` para escolher outro texto |
| uma lista chega como texto numerado | passou de `Capabilities.MaxListItems` do canal | divida em mensagens menores, ou aceite o texto (a resposta em número funciona igual) |

## Veja também

- [Telegram](chatbot-telegram), [Discord](chatbot-discord), [Slack](chatbot-slack),
  [Teams](chatbot-teams), [WhatsApp oficial, Messenger e Instagram](chatbot-whatsapp),
  [gateways](chatbot-gateway), [conversa em etapas](chatbot-fluxo)
- [Plugins de segurança](seguranca), [HTTPS](https)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `ChatStoreExample`: onde guardar o estado da conversa do bot ([`Delphi/Console/ChatStoreExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ChatStoreExample) e [`Lazarus/Console/ChatStoreExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ChatStoreExample)).
- `ChatBotExample`: bot de chat: webhook e um comando ([`Delphi/Console/ChatBotExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ChatBotExample) e [`Lazarus/Console/ChatBotExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ChatBotExample)).
- `ChatMessengerExample`: bot no Messenger ([`Delphi/Console/ChatMessengerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ChatMessengerExample) e [`Lazarus/Console/ChatMessengerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ChatMessengerExample)).
