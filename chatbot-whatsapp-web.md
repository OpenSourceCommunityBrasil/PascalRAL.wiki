[Home](home) \> [Chatbot](chatbot) \> WhatsApp Web (sem API oficial)
# Chatbot no WhatsApp Web (sem API oficial)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> [!CAUTION]
> **Isto não usa a API oficial do WhatsApp.** A aplicação entra como um **aparelho
> vinculado** de um número comum, como o [Baileys](https://github.com/WhiskeySockets/Baileys)
> (TypeScript) e o [whatsmeow](https://github.com/tulir/whatsmeow) (Go) fazem. 
> - O número **pode ser banido**, ainda mais com envio em massa. Limite a quantidade de mensagens
>   por minuto e garanta contato mútuo entre quem envia e quem recebe para reduzir os riscos.
> - O **protocolo muda sem aviso** e pode quebrar a qualquer momento (manutenção
>   contínua). Para produção, prefira o [WhatsApp oficial (Cloud API)](chatbot-whatsapp)
>   ou um [gateway REST](chatbot-gateway).
> - Deixe os **limites de envio baixos** (o canal já vem com padrões conservadores).

> Nível: avançado

**Em uma frase:** o canal `TRALChatWhatsAppWeb` conversa com o `web.whatsapp.com` pelo
mesmo protocolo do WhatsApp Web (handshake Noise, criptografia Signal ponta a ponta,
nós binários e protobuf), parea por QR ou por código, e entrega as mensagens no mesmo
[modelo único](chatbot) dos outros canais do robô.

**Você vai precisar:** RAL 2.0 com os pacotes `RALModuleChatPackage`,
`RALModuleChatWhatsAppWebPackage` (e o `RALModuleChatWhatsAppWebDsgn` para a IDE). O
canal traz junto `RALNetPackage` (soquetes e TLS), `RALModuleWebSocketPackage` (o
cliente WebSocket), `RALCryptoCurvesPackage` (Curve25519, AES-GCM, HKDF) e
`RALModuleProtobufPackage`. Não precisa de servidor acessível pela internet: o canal
mantém a sua própria conexão de saída (não é por webhook).

## Os componentes

| componente | paleta | para |
|---|---|---|
| `TRALChatWhatsAppWeb` | RAL - Client Plugins | o canal: conexão, pareamento, sessão, envio e recebimento |
| `TRALChatBot` | RAL - Standalone | o robô que recebe o que o canal traz ([Chatbot](chatbot)) |

## Ligando e pareando

O canal precisa de um `Bot` (que tem o `Store` onde a sessão fica guardada). Com `Active`
em `True`, uma thread conecta, faz o handshake e pede o pareamento. Na primeira vez você
mostra um QR ou um código; depois a sessão fica no `Store` e reiniciar **não** pede novo
pareamento.

### Por QR

```pascal
  FWhats.Bot := FBot;
  FWhats.OnQRCode := WhatsQRCode;
  FWhats.OnLoggedIn := WhatsLoggedIn;
  FWhats.Active := True;
```

```pascal
procedure TForm1.WhatsQRCode(Sender: TRALChatWhatsAppWeb; const AText: StringRAL);
begin
  // AText é "ref,chave-noise,chave-identidade,segredo-adv" (base64, por vírgulas);
  // desenhe-o como um QR e escaneie em Aparelhos conectados > Conectar um aparelho
  MostrarQR(string(AText));
end;
```

### Por código de pareamento (pelo número)

Em vez do QR, peça um código de 8 caracteres e digite-o no celular em
**Aparelhos conectados \> Conectar com número de telefone**. Chame enquanto o canal
está pareando (estado `cwsPairing`):

```pascal
  vCodigo := FWhats.RequestPairingCode('5531999998888'); // só dígitos, com o código do país
  ShowMessage('Digite no WhatsApp: ' + string(vCodigo));
```

## O que o canal faz

- **Texto** nos dois sentidos, privado e em grupo.
- **Mídia**: recebe imagem, vídeo, áudio e documento (baixados e decifrados sob demanda
  com `LoadMedia`/`Media.Open`), e envia (cifra, sobe ao servidor de mídia e monta a
  mensagem). O recebimento de mídia é o mesmo modelo dos outros canais.
- **Grupos**: recebe (processa a chave do remetente) e envia (distribui a sua chave aos
  membros e manda a mensagem cifrada ao grupo).
- **Localização, contato, reação.**
- **Presença** ("digitando") e **leitura**.
- **Sessão Signal** ponta a ponta: chaves e identidade guardadas no `Store` do robô; as
  prekeys são enviadas ao conectar para que outros possam abrir conversa com o aparelho.
- **Mensagem que não decifra** (sessão fora de sincronia, prekey já usada, store trocado):
  o canal pede o reenvio ao remetente (*retry receipt*, até 4 vezes por mensagem; do segundo
  pedido em diante vai também uma prekey nova, a mesma para o mesmo aparelho enquanto ele não
  a usa) e decifra o reenvio. Só a mensagem que já foi decifrada é tratada como repetida.
- **Pedido de reenvio de quem não leu a nossa mensagem**: o canal cifra de novo a mensagem
  só para a conversa dela. O atributo `recipient` só vale quando o pedido vem de outro aparelho
  da própria conta (como no whatsmeow); um contato não consegue pedir a mensagem mandada a outra
  pessoa. Os contadores desses pedidos ficam em memória, com teto (4096 de cada lado) e validade
  de uma hora.
- **Nó que não se lê ou que falha** (protobuf inválido numa chave de grupo, nó binário quebrado):
  é recusado sozinho e registrado no `OnLog`/`OnError` do robô; a conexão e a sessão continuam.
  Só um quadro que não abre no Noise, ou uma escrita no socket que falha no meio, derruba a
  conexão (e o canal reconecta com as esperas de sempre).

## Propriedades e eventos

| membro | para |
|---|---|
| `Active` | liga/desliga; a thread cuida de conectar, parear e reconectar |
| `Bot` | o robô (e o `Store` da sessão) |
| `OnQRCode` | o texto do QR a desenhar na primeira conexão |
| `OnState` | mudou o estado: `cwsOffline`, `cwsConnecting`, `cwsPairing`, `cwsOnline` |
| `OnLoggedIn` | conectou como aparelho vinculado (também após reconectar) |
| `RequestPairingCode(telefone)` | pede o código de 8 caracteres do pareamento por número |
| `LogOut` | desvincula o aparelho e apaga a sessão do `Store` |
| `Browser` | o nome mostrado como o aparelho vinculado (padrão `RAL`) |
| `LoginTimeout` | segundos à espera do pareamento/login (padrão 120) |
| `ServerURL` | o endereço do servidor; troque só para um servidor de teste ou proxy |

No Object Inspector, o verbo **"Testar sessão"** conecta e diz o número conectado (ou
por que não), útil para parear uma vez em tempo de projeto.

## Limites conhecidos

- **Multi-aparelho parcial:** o canal endereça a sessão Signal pelo número do usuário,
  não por cada aparelho dele. Funciona para o aparelho principal; a entrega às cópias
  vinculadas de cada contato (a expansão por USync) ainda é um ponto a amadurecer contra
  o serviço real.
- **Envio de mídia:** a cifra e a montagem da mensagem estão prontas e testadas; o envio
  propriamente dito faz um `POST` ao servidor de mídia do WhatsApp, que só dá para provar
  contra o serviço real.
- O protocolo é recriado a partir do Baileys/whatsmeow e **só se prova de verdade com um
  número de teste**. Trate como experimental.

## Limites de proteção

Valem para o processo todo (variáveis globais de `RALWhatsAppBinary`) e já nascem ligados:

| variável | padrão | o que limita |
|---|---|---|
| `RALWhatsAppMaxNodeDepth` | 256 níveis | o aninhamento dos nós de um quadro recebido (o decodificador é recursivo; um quadro real tem poucos níveis) |
| `RALWhatsAppMaxInflatedSize` | 64 MB | o tamanho de um quadro comprimido depois de inflado (o quadro maior que o protocolo carrega tem 16 MB) |

`0` desliga cada um; o `RALMaxDecompressedSize` do processo (1 GB) continua valendo para a
inflação. Um quadro acima de um limite é recusado sozinho, a conexão continua.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "Testar sessão" diz que não tem Bot | o canal sem `Bot` | ligue um `TRALChatBot` antes de `Active` |
| nunca sai de `cwsPairing` | o QR não foi escaneado ou o código não foi digitado | mostre o `OnQRCode` ou chame `RequestPairingCode` e digite no celular |
| "o pareamento não verificou" | o servidor respondeu um `pair-success` que a assinatura ADV não confirma | o protocolo pode ter mudado; atualize o RAL |
| desconecta e volta sozinho | queda de rede: a thread reconecta com espera crescente | nada; a sessão continua no `Store` |
| o número foi banido | uso contra os termos (mais com envio em massa) | use um número de teste e limites baixos |

## Veja também

- [Chatbot](chatbot), [WhatsApp oficial, Messenger e Instagram](chatbot-whatsapp),
  [Gateways REST (WhatsApp não oficial)](chatbot-gateway)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `ChatWhatsAppWebExample`: WhatsApp sem API oficial (número de teste!) ([`Delphi/Console/ChatWhatsAppWebExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ChatWhatsAppWebExample) e [`Lazarus/Console/ChatWhatsAppWebExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ChatWhatsAppWebExample)).
