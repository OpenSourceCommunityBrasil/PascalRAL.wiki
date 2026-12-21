[Home](home) \> [Atualizar de versão](atualizacao) \> Migrar para a 2.0
# Migrar para a 2.0

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

O nome também mudou na 2.0: o projeto agora é **Pascal Rapid API Library**. Não muda nada no código; a sigla RAL e o nome PascalRAL continuam.

**Em uma frase:** a 2.0 reorganizou as pastas e os pacotes do RAL: o núcleo
ficou menor, cada recurso opcional ganhou um pacote próprio, e alguns pacotes
mudaram de nome, de uma vez, para não mudar mais.

**Você vai precisar:** saber quais pacotes do RAL você tem instalados hoje. O
[instalador](instalacao) faz tudo desta página sozinho: ele troca os pacotes
antigos pelos novos e já marca os que herdaram o que você usava. Esta página é
para quem instala à mão, compila os fontes direto ou tem pacotes próprios que
exigem os do RAL.

As mudanças de código da 2.0 (servidor com plugins, corpo sem cópias...) estão em
[Atualizar de versão](atualizacao#12--20-). Os seus **projetos** (formulários, código e `.dproj`/`.lpi`)
o [migrador de projetos](migrador) leva da 1.x para a 2.0 e diz o que ficou para você.

## O que saiu do núcleo

O `PascalRAL` agora tem só o servidor, o cliente, as rotas, os parâmetros, os
plugins básicos (segurança, CORS, compressão, cifra, fila), compressão gzip,
criptografia e utilitários. O resto virou pacote à parte:

| Recurso | Pacote na 2.0 | Delphi | Lazarus |
|---|---|---|---|
| Autenticação: Basic, JWT, Digest, OAuth2 | `RALPluginAuthPackage` | `pkg\Delphi\D<versão>\Plugins` | `pkg\Lazarus\Plugins` |
| Certificado automático (`TRALSelfSignedPlugin`) | `RALPluginTLSPackage` | `pkg\Delphi\D<versão>\Plugins` | `pkg\Lazarus\Plugins` |
| Storages BIN, JSON e CSV | `RALStoragePackage` | `pkg\Delphi\D<versão>\Storage` | `pkg\Lazarus\Storage` |
| Servir site e arquivos (`TRALWebModule`) | `RALModuleWebPackage` | `pkg\Delphi\D<versão>\Modules` | `pkg\Lazarus\Modules` |
| Swagger e Postman | `RALModuleSwaggerPackage` | `pkg\Delphi\D<versão>\Modules` | `pkg\Lazarus\Modules` |

As classes **não mudaram de nome**, e as units também não (`RALAuthentication`,
`RALStorageBIN`, `RALWebModule`, `RALSwaggerModule`...). O que muda é o pacote
que você instala e, no Lazarus, o pacote que o seu projeto exige.

## Pacotes renomeados

| 1.x (Delphi) | 1.x (Lazarus) | 2.0 |
|---|---|---|
| `PascalRAL`, `PascalRALDsgn` | `pascalral`, `pascalraldsgn` | os mesmos |
| `IndyRAL`, `SynopseRAL`... (todos os motores) | `indyral`, `synopseral`... | os mesmos |
| `RALDBPackage` | `raldbpackage` | `RALDBPackage` + `RALDBDsgn` (o de design separado) |
| `RALDBFireDACLink` | — | `RALDBFireDACPackage` + `RALDBFireDACDsgn` |
| `RALDBFireDACObjects` | — | `RALDBFireDACDAOPackage` |
| `RALDBZeosLink` | `raldbzeoslink` | `RALDBZeosPackage` + `RALDBZeosDsgn` |
| — | `raldbsqldblink` | `raldbsqldbpackage` + `raldbsqldbdsgn` |
| `RALBSONStorage` | `raldbbson` | `RALStorageBSONPackage` |
| `RALZStdCompress` | `ralzstdcompress` | `RALCompressZStdPackage` |
| `RALBrotliCompress` | `ralbrotlicompress` | `RALCompressBrotliPackage` |
| `RALXMLPackage` | `ralxmlpackage` | `RALModuleXMLPackage` |
| `RALSOAPPackage` | `ralsoappackage` | `RALModuleSOAPPackage` + `RALModuleSOAPDsgn` |
| `RALWizard` | `ralwizardpack` | `RALWizardDsgn` |
| `UniGUIRAL` | — | `UniGUIRAL` (execução) + `UniGUIRALDsgn` (design) |

O padrão dos nomes daqui para a frente: `RAL<Categoria><Item>Package` para o
pacote e `RAL<Categoria><Item>Dsgn` para o de design. Os motores continuam
`<Motor>RAL` de propósito: o nome lembra que **o RAL não funciona sem um motor
instalado**.

## As pastas (*library path*)

| 1.x | 2.0 |
|---|---|
| `base` | `core` (servidor, cliente, rotas, parâmetros, a base dos plugins e da autenticação) e `storage` |
| `base\plugins` | `plugins` (os do núcleo), `plugins\auth`, `plugins\tls` |
| `base\modules` | `common` (o que era utilitário do núcleo), `modules\web`, `modules\swagger` |
| `utils` | `common`, `compress`, `crypto`, `storage` |
| `others` (units do RAL + submódulos) | `others` só com os submódulos (`ZSTD`, `pascal_brotli`); as units do RAL foram para `bindings`, `compress\zstd`, `compress\brotli`, `storage\bson`, e o BSON não precisa mais do `kxBSON` |
| `database`, `database\FireDAC`... | os mesmos |
| `engine\<motor>` | os mesmos; o MsQuic e o Sagui também precisam de `bindings` |

Modelo mínimo, Indy + NetHTTP, só código:
```
$(PascalRAL)\core;$(PascalRAL)\common;$(PascalRAL)\compress;$(PascalRAL)\crypto;$(PascalRAL)\plugins;$(PascalRAL)\engine\indy;$(PascalRAL)\engine\netHTTP
```

Acrescente o que usar: `plugins\auth` (autenticação), `storage` (storages e
DBWare), `modules\web`, `modules\swagger`, `database` e `database\FireDAC`
(banco), `bindings` (MsQuic, Sagui). Um arquivo que falta em `others` é sempre
um submódulo que não foi baixado: `git submodule update --init --recursive`.

Quem compila os fontes direto (sem pacotes) e esquece uma pasta vê
`F2613 Unit 'RALAuthentication' not found` (ou outra unit): a tabela acima diz
de qual pasta ela é.

## JSON, BSON, erros e bibliotecas

- **JSON próprio.** `RALJson` é o parser e o gravador do RAL, iguais no Delphi e no
  FPC; não há mais fpJSON, `System.JSON`, lkJSON ou uJSON por baixo, nem os defines
  `RALlkJSON`/`RALuJSON` no `PascalRAL.inc`. Os nomes de antes continuam
  (`TRALJSONValue`, `AsInteger`, `AsFloat`, `JsonType`, `TRALJSON.ParseJSON`); o que
  saiu é o acesso ao objeto da biblioteca de baixo (`JsonObject`, `GetJsonObj`,
  `SetJsonObj`). Os nomes novos são `Kind`, `AsInt64`, `AsNumber`.
- **Texto que não é JSON levanta exceção.** Na 1.x o `TRALJSON.ParseJSON` de um texto
  inválido (ou vazio) devolvia `nil` no Delphi; agora levanta `ERALException` com a
  posição do byte onde o texto deixou de ser JSON, nos dois compiladores. Quem testava
  `if vJSON = nil` passa a pegar a exceção. O `ParseJSON` de um stream continua lendo o
  stream inteiro, desde o começo, qualquer que seja a posição; para ler só o resto, use
  `TRALJSON.LoadFromStream`.
- **BSON próprio.** `RALBSON` (`TRALBSON.Encode`, `Parse`, `SaveToStream`) lê e grava
  BSON por cima do `TRALJSON`; o storage BSON usa ele e não precisa mais do submódulo
  `kxBSON` (tire `others\kxBSON\Source` do *library path*). No modo canônico, o
  padrão do `Parse`, um Int64 volta como `{"$numberLong": "..."}`; `Parse(dados, False)`
  devolve o número.
- **Erros com código.** As exceções do RAL são `ERALException` (`RALExceptions`), com
  `ErrorCode` estável (`RALErrorCodes`), e a mensagem de um erro com código começa por
  `[RAL <código>]`. Quem compara o texto de `E.Message` passa a comparar o
  `ErrorCode`; `on E: Exception` continua pegando tudo.
- **Bibliotecas dinâmicas.** `RALExternalsLibraries` saiu; quem carregava uma DLL ou
  `.so` por ela usa `TRALDynLibs` (`RALDynLibs`): `Create(nome)` carrega ou levanta
  `ERALException`, `Bind`/`TryBind` resolvem cada função.
- **Profundidade com limite.** `TRALJSON.ParseJSON`, `LoadFromStream` e
  `TRALJSONParser` param em `RALJSONDefaultMaxDepth` (512) níveis quando não se diz
  outro `MaxDepth`; `TRALBSON.Parse`, `Encode` e `SaveToStream` em
  `RALBSONDefaultMaxDepth` (o mesmo). Um documento mais fundo levanta
  `ERALException` (2041 no JSON, 3013 no BSON); passe `MaxDepth = 0` para não ter
  limite.
- **`TRALJSONObject.GetName` fora da faixa** levanta `EListError`, como o
  `TStringList` de antes; os nomes agora ficam em UTF-8, num índice de hash a partir
  de 9 membros (buscar não muda nada: uma árvore lida por várias threads continua
  segura).
- **`RALJSONNumberText`** devolve os dígitos do próprio número (inteiro de qualquer
  tamanho, decimal sem os zeros à direita); só um expoente passa por `Double`, e um
  número fora da faixa do `Double` sai como foi escrito, não `-1`.
- **`StringToStream` copia os bytes** do texto, também no Delphi (antes passava pela
  página ANSI). O hash de um texto acentuado (`HashAsString`), as sobrecargas
  binárias de Base64, hexadecimal e cifra, e um campo multipart dado por `AsString`
  passam a ver UTF-8 no Delphi, o mesmo que o FPC sempre viu.

## Limites e comportamentos que mudaram

A 2.0 já quebra compatibilidade, então os limites de proteção nascem **ligados**, com
folga; cada um se desliga com `0`.

- `RALMaxDecompressedSize` nasce em 1 GB (era sem limite). Uma resposta comprimida
  lida em pedaços conta inteira: um fluxo SSE comprimido que passe de 1 GB
  descomprimido para; ponha `0` se for o seu caso.
- Os storages BIN, JSON e BSON recusam um campo texto com `Size` acima de
  `RALMaxStringFieldSize` (1 MB) ou uma escala decimal acima de 64
  (`RALIsFieldSize`); texto maior viaja como memo.
- O storage BSON escreve o dataset registro a registro (a memória não cresce com o
  dataset; antes montava a árvore inteira, um objeto por célula), com os mesmos bytes de
  antes; um double sai com os seus bits exatos - antes, no Win64 e no FPC, o texto de 17
  dígitos não voltava ao mesmo valor (um terço dos doubles no Win64, quase todos no FPC,
  e `MaxDouble` levantava). O `-0` continua saindo como `+0`.
- O JSON RAW casa os valores pelo nome do membro e deixa nulo o que veio `null` ou
  faltou; um valor que não é do tipo do campo levanta exceção em vez de virar `-1`.
- O CSV guarda as quebras de linha e os espaços das pontas de um texto (entre aspas,
  como a RFC 4180 permite).
- `TRALStorageCSV.ReadLine` devolve `TRALCSVValues` (array de `StringRAL`), não um
  `TStringList`: só afeta quem herda do storage CSV.
- `TRALHTTPCoder.DecodeURL(texto, False)` mantém o `+` (caminho e userinfo de URI);
  sem o segundo parâmetro, continua a regra de formulário. `EncodeHTML` só escapa
  `& < > " '`, e `DecodeHTML` lê referências numéricas e os nomes do HTML 4.
- `TRALHexadecimal` aceita maiúsculas e levanta para dígito inválido ou ímpar.
- `HideErrorDetails` nasce `True` (era `False`): o 500 diz só `Internal Server Error`,
  e o `OnServerError` recebe a exceção inteira. No desenvolvimento, desligue-o ou use
  `DeveloperMode` com o seu IP em `DeveloperIPs`.
- `TRALMemoryStore.MaxKeys` nasce em 1 milhão de chaves (era sem teto): passado dele,
  a chave nova empurra a mais antiga para fora.
- O parâmetro da rota vence um cabeçalho, cookie, campo ou query de mesmo nome em
  `ParamByName`; a query de mesmo nome é descartada.
- Os segmentos do caminho não são mais aparados: `/admin%20` não acha a rota `admin`
  (404).
- As rotas de um servidor rodando só crescem: mudar ou tirar uma rota no ar levanta
  `ecRouteInUse` (antes passava, sem segurança nenhuma contra os pedidos em andamento).
  Ver [Rotas com o servidor rodando](rotas#rotas-com-o-servidor-rodando). Código que
  percorre as rotas na hora do pedido usa `Routes.Live` (o retrato publicado), nunca
  `Items`; uma classe de rota com propriedades próprias chama `CheckChange` nos setters.
- `TRALStringListSafe` deixou de ser um `TStringList` ordenado: é um mapa por hash
  (chaves comparadas como `RALSameName`), na ordem em que as entradas foram
  acrescentadas ou tocadas (`Touch`). `Lock` só trava, não devolve mais a lista; entre
  `Lock` e `Unlock` usam-se `Find`, `Insert`, `Touch`, `Delete`, `First`/`Next`, `Keys` e
  `Objects`. Saíram `Get`, `GetName`, `GetObject`, `Remove` por índice e `Values`.
  `TRALAddressTable.MakeRoom` recebe o `TRALStringListSafe`.
- A página de status (`/`) responde só "Server OnLine", sem a versão do RAL nem a do
  motor; `%ralengine%` no seu `ServerStatus` põe o motor de volta.

Na autenticação e na criptografia, cada mudança tem o seu jeito de voltar:

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| [Cifra de corpo](criptografia-externa) com `Key` | opcional: corpo em claro passava | exigida nos dois sentidos: o servidor responde 415 a corpo em claro e 406 a pedido sem `Accept-Encription`; o cliente recusa resposta abaixo de 400 em claro (`ecCryptAnswerPlain`) | `TRALCriptoPlugin.Required := False` e `CriptoOptions.Required := False` |
| Chave da cifra de corpo | usada crua (`rkdNone`) | PBKDF2 (`RALCriptoKeyDerivation = rkdPBKDF2`), sal em `RALCriptoKeySalt`; **as duas pontas com o mesmo sal e a mesma derivação** | `RALCriptoKeyDerivation := rkdNone` nas duas pontas, com chave do tamanho do AES |
| MAC da cifra de corpo | só o corpo | amarrado à troca: direção, método, `Encription-Nonce` e status da resposta. Um RAL anterior não conversa com a 2.0 com a cifra ligada | atualize as duas pontas juntas |
| Corpo cifrado repetido | aceito | nonce fora de `ReplayWindow` (300 s) ou já visto é 400 (`ReplayCacheSize` 1 000 000) | `ReplayWindow := 0` |
| Buscas do OAuth2 e do OIDC (JWKS, introspecção, discovery, token) | Indy e fpHTTP não conferiam o certificado | `FetchSSL.Required` e `FetchSSL.Verify = svAlways`; pin e `OnValidateFetchCert` aceitos | `FetchSSL.Required := False` (http), `FetchSSL.Verify := svEngine` |
| Logins [OIDC](oidc) em andamento | sem teto | `MaxLoginsPerIP` 1000 e `MaxPendingLogins` 100 000 (429) | `0` em cada um |
| Introspecção de token | uma pergunta por Bearer desconhecido | Bearer fora do formato da RFC 6750 nem é perguntado; `IntrospectionCacheSize` 10 000, `MaxIntrospections` 16 ao mesmo tempo | `0` em cada um |
| `TRALPasswordList` ([Basic](senhas)) | Argon2id a cada pedido | login aceito vale `CacheSeconds` (60), por um HMAC dele; `MaxConcurrent` 16 hashes ao mesmo tempo | `0` em cada um |
| Chave RSA | qualquer tamanho e expoente | 1024 a `RALRSAMaxBits` (16384) bits, expoente ímpar de 3 a 2^32-1 | aumente `RALRSAMaxBits` |
| Cliente público do OAuth2 (sem segredo) | recebia `client_credentials`, introspecção e revogação | só `authorization_code` e `refresh_token` | — |
| `RouteScopes` com rota que não existe | a rota ficava sem escopo | o servidor não ativa (`ecOAuth2RouteScope`) | corrija a linha |
| `TRALCriptoOpenSSL` | ECB, IV fixo (zeros), sem MAC | IV aleatório, CBC e HMAC-SHA256: o formato do `TRALCriptoAES` com `rkdNone` e sem o contexto da troca. `cotAES*_ECB` e a propriedade `IV` saíram | AES cru com IV próprio: `TRALOpenSSL.EncryptAESStream` |
| Cliente SCRAM (MQTT, SMTP, IMAP, POP3) | aceitava qualquer número de iterações e um sucesso sem prova do servidor | de `MinIterations` (4096) a `MaxIterations` (1 000 000); um sucesso sem a assinatura `v=` do servidor (RFC 5802) recusa o login | `TRALSCRAMClient.MinIterations := 1`; `MaxIterations := 0` tira o teto |

Na rede, nos motores, nos plugins e no WebSocket, o mesmo:

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Conexões do [`TRALBalancer`](balanceador-dedicado) | sem limite | `MaxConnections` 10000 | `0` |
| Resposta que o servidor de trás do `TRALBalancer` termina fechando a conexão (sem `Content-Length` nem `chunked`) | ia ao cliente como veio: um corte no caminho (um FIN forjado, ou um fim https sem close_notify na OpenSSL 3) chegava como resposta inteira | ao cliente HTTP/1.1 vai em `chunked`, e um corte chega como o último pedaço faltando; com um servidor https, um fim sem close_notify é corte; o cliente HTTP/1.0 segue lendo até o fechamento | — |
| Cache de respostas | sem teto | `MaxEntries` 10000 e `MaxCacheSize` 64 MB por processo. A chave mudou de formato (esquema, host, nomes e valores codificados, params em ordem): o que está num store compartilhado deixa de ser achado uma vez | `0` em cada um |
| Força bruta, flood e rate limit | cada endereço IPv6 é um cliente | um `/64` é um cliente; força bruta e flood guardam até `MaxEntries` (100000) clientes | `IPv6Prefix := 128`; `MaxEntries := 0` |
| `rkUser` do rate limit | contava o nome | conta o nome junto do endereço de onde veio | — |
| `TRALMethodOverridePlugin` | `?_method=` valia | `QueryParam` nasce vazio; o cabeçalho `X-HTTP-Method-Override` continua | `QueryParam := '_method'`, de preferência com [CSRF](csrf) |
| `TRALForwardedPlugin` ([atrás de proxy](atras-de-proxy)) | o `Host` vinha do `X-Forwarded-Host` | só com `TrustForwardedHost` (nasce `False`); `TrustForwardedProto` (`True`) faz o mesmo com o esquema. Listas desiguais: vale o valor mais à direita | `TrustForwardedHost := True` |
| `/metrics` do `TRALMetricsPlugin` | aberto | atrás da autenticação do servidor | `PublicPath := True` |
| Linhas esperando a thread do [log](operacao) (`TRALLogPlugin`) | sem teto: com o console pausado ou o disco parado, as linhas de todos os pedidos se acumulavam na memória | `MaxQueuedSize` 8 MB; a linha além dele é descartada e contada em `DroppedLines` | `MaxQueuedSize := 0` |
| Exceção num método do [hub](hubs) | o texto ia ao cliente | "O método X falhou no servidor"; `ACall.Fail` vai como está | `DetailedErrors := True` |
| Grupos que o cliente do hub entra sozinho | sem teto | `MaxClientGroups` 32; `OnJoin` pode recusar o `hub.join` | `MaxClientGroups := 0` |
| Tokens do negotiate do [SignalR](signalr) | sem teto | `MaxPendingTokens` 10000 | `0` |
| Rota [WebSocket](websocket) atrás de autenticação, `AllowedOrigins` vazio | qualquer origem | só a própria origem | `AllowedOrigins` com `*` |
| Envios do [WebSocket](websocket) (`Send`, `SendBinary`, `Broadcast`, `SendToGroup`, `SendToUser`, `SendTo`, o `Emit` do [hub](hubs)) | o hub mandava a difusão a cada conexão em série, na thread de quem chamou: um cliente que não lia segurava a chamada, todos os clientes depois dele e o relógio do keep-alive até o `SendTimeout`; o `MaxQueued` só valia no mORMot2 `smAsync` | só enfileiram, e threads de escrita esvaziam a fila de cada conexão: o `True` e as contagens de um envio dizem que a mensagem foi enfileirada, não escrita. `MaxQueued` (4 MB) vale em todos os motores (Indy, fpHTTP e `smThreads` também); um envio do hub a um cliente acima dele o fecha com 1008 na hora, e `Send` antes espera `SendTimeout` por espaço | `MaxQueued := 0` tira o teto |
| `Send` e `SendOthers` do [SignalR](signalr) (e o ping e o aviso de fechamento do servidor parando) | mandavam a cada conexão em série com o `Send` da conexão, que espera até o `SendTimeout` por espaço quando a fila dela passou do `MaxQueued`: um cliente que não lia segurava a difusão e todos os clientes depois dele | só enfileiram, pelo `TRALWebSocketHub.SendToList`, com o registro e o quadro montados uma vez para todos; um cliente com mais de `MaxQueued` (4 MB, em `SocketRoute`) esperando é fechado com 1008 na hora (o `withAutomaticReconnect()` volta). A resposta a quem chamou (resultado de `invoke`, itens de `stream`) continua esperando espaço até o `SendTimeout`, porque é o freio de uma conexão sobre a própria chamada | `SocketRoute.MaxQueued := 0` tira o teto |
| `TRALConcurrencyPlugin` no balanceador, no broker MQTT e nos servidores de e-mail | esperava `MaxQueueWait` e parava a thread | 503 na hora (`TRALServer.RunsOnEventLoop`) | — |
| Cliente [Redis](redis) | confiava no tamanho e na profundidade da resposta | string acima de `RALRedisMaxBulkSize` (512 MB) ou mais funda que `RALRedisMaxDepth` (64) é `ERALRedisError` | `RALRedisMaxBulkSize := 0`; aumente `RALRedisMaxDepth` |
| Cookie `Sticky` do upstream ([balanceador](balanceador)) | hash do endereço do servidor | HMAC sob `Sticky.Secret`; sem segredo, vale só no processo e até ele reiniciar | dê o mesmo `Secret` aos balanceadores de um serviço |
| Conexões do Indy e do fpHTTP | sem limite | `MaxConnections` 1000 (cada conexão aberta segura uma thread) | `0` |
| Conexão calada no Indy e no fpHTTP (antes do pedido, no meio dele ou entre dois mantidos) | sem prazo | fechada depois de `SessionTimeout` (30 s) | `SessionTimeout := 0` |
| Cabeçalho do pedido no fpHTTP ([detalhes](internos-motores)) | no fcl-web 3.2, sem teto: uma linha sem CRLF crescia até o prazo de leitura, e qualquer número de linhas passava; no 3.3 o RAL desligava os limites do fcl-web | 431 acima de `MaxHeaderSize` (64 KB: no 3.2 o cabeçalho todo, no 3.3 cada linha) ou de `MaxHeaderCount` (1000 linhas) | `MaxHeaderSize := 0`, `MaxHeaderCount := 0` |
| Porta do [FastCGI](fastcgi), do [SCGI e do uwsgi](scgi-uwsgi) | qualquer endereço, qualquer servidor web | escuta em `127.0.0.1` e só aceita `AllowedPeers` (vazio = esta máquina) | `IPConfig.IPv4Bind` e o IP do servidor web em `AllowedPeers` (`*` = qualquer um) |
| `svAlways` e `ACert.Trusted` no cliente ([HTTPS no cliente](https-cliente-ral)) | no Indy e no fpHTTP, só cadeia e datas | também o nome do host: um `OnValidateServerCert` que responde `ACert.Trusted` recusa um certificado válido de outro nome | um pin para aquele certificado |
| Redirect para outra origem (Indy, fpHTTP, netHTTP) | levava o `Authorization` e os cookies da aplicação | só os cookies que o jar guarda para o destino | — |
| Corpo do pedido nos motores que o guardam antes do RAL (fpHTTP, Sagui, [FastCGI](fastcgi), [SCGI e uwsgi](scgi-uwsgi), [XSocket](motor-xsocket), [NgHttp2](motor-nghttp2), MsQuic) | sem plugin, sem teto: a biblioteca guardava tudo | `RALMaxRequestBody` 1 GB (unit `RALContent`), ou o `TRALLimitsPlugin.MaxRequestSize` quando ele diz um; passado dele, 413. No Sagui a libsagui fecha a conexão sem resposta (antes, com `MaxRequestSize`, vinha um 413 depois de a biblioteca guardar o corpo inteiro) | `RALMaxRequestBody := 0` |
| Resposta guardada pelo [cliente](cliente) | sem teto | `TRALClient.MaxResponseSize` 1 GB, contado no corpo como chega (antes de descomprimir); passado dele a chamada falha com `rteOther` e o erro 6408. Os pedaços entregues a `OnReceiveData` sem `KeepStreamBody` não contam | `MaxResponseSize := 0` |
| Cabeçalhos de um pedido no [NgHttp2](motor-nghttp2) | sem teto | `MaxHeaderListSize` 64 KB (nome + valor + 32 por campo, depois do HPACK), anunciado no `SETTINGS_MAX_HEADER_LIST_SIZE`; passado dele, 431 sem passar pelos plugins | `MaxHeaderListSize := 0` |
| Corpo acima do teto no NgHttp2 | `RST_STREAM REFUSED_STREAM` (o cliente podia reenviar) e, no mesmo pacote, o pedido rodava com o corpo cortado | 413 na hora, sem o corpo; o resto é ignorado | — |
| `ExecuteInPollThread` do NgHttp2 | uma resposta em fluxo acima de 1 MB parava a thread de poll 30 s; `Detach` a prendia para sempre | na thread de poll não há escritor ao vivo: o `Send` sai inteiro quando o handler volta, `Detach` levanta exceção, e o `TRALConcurrencyPlugin` responde 503 na hora (`RunsOnEventLoop`) | deixe `ExecuteInPollThread` desligado para rotas em fluxo |
| `RaiseError` no Sagui | relançava a exceção dentro do callback C: o processo caía | não faz nada no Sagui: o 500 é a resposta e o `OnServerError` recebe a exceção | — |
| IP do cliente no mORMot2 (`TRALSynopseServer`) | vazio virava `127.0.0.1`; o motor mudava a global `RemoteIPLocalHostAsVoidInServers` do mORMot2 para o processo inteiro | cada modo pergunta o endereço; o que continua desconhecido fica vazio. A global não é mais tocada | — |

No [GraphQL](graphql) e no [RQL](dbware-recursos):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Tamanho do documento GraphQL | sem teto | `MaxTokens` 50000: o parser para antes de ocupar memória | `0` |
| Erros da validação | todos | para em `MaxErrors` (100), com um erro a mais avisando | `0` |
| Aninhamento do GraphQL | sem teto | acima de 256 níveis é recusado sempre (protege a pilha) | — |
| Introspecção | sem teto | 500 campos, 20 níveis, e `__schema`, `__Type.fields`, `__Type.inputFields`, `__Type.interfaces` e `__Type.possibleTypes` uma vez cada por operação; a do GraphiQL passa | — |
| Exceção num resolver | o texto ia ao cliente | segue o `HideErrorDetails` (ligado): texto genérico; `AInfo.Fail` vai como está | `HideErrorDetails := False` |
| `variables` que não é JSON | 500 | erro do pedido (200 ou 400 conforme o `Accept`) | — |
| Grupos `and`, `or` e `not` do RQL | sem teto | 64 níveis (`RALDBFilterMaxNesting`); mais fundo é 400 | — |
| `sort()` ou `limit()` dentro de `and()`, `or()` ou `not()` | access violation, 500 | 400 com a mensagem do parser | escreva-os fora do grupo: `rql=and(...),sort(-id)` |

No [DBWare](dbware), nas [stored procedures](stored-procedures) e na [Data API](dbware-recursos):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| SQL do cliente sem `OnValidateSQL` (`TRALDBModule`, `TRALFDConnection`) | rodava qualquer SQL | recusado: 403 `SQL from the client refused` | `AllowAnySQL := True`, ou uma regra no `OnValidateSQL` |
| SQL recusado pelo `OnValidateSQL` | 500, e com o `HideErrorDetails` ligado o motivo não chegava | 403 com o motivo, também em cada comando do `applyupdates` | — |
| `ProcOptions.Schemas` vazio | qualquer esquema que viesse no nome (`esquema.nome`) | nome com esquema é 404, de qualquer esquema (`proc/public.total`, `mydb.total` num dataset); sem esquema, os que a conexão procura, nunca um do sistema (`pg_*`, `information_schema`, `mysql`, `sys`, `performance_schema`) | liste o esquema em `Schemas`, ou chame pelo nome curto |
| Filtro ou `_sort` da Data API em coluna de `HiddenFields`, fora de `Fields` ou no `TenantField` | aceito | 400, como coluna que não existe | o `DefaultSort` pode usar qualquer coluna |

Na [configuração](configuracao), no [agendador](agendador), no [plugin de saúde](operacao) e na [fila de jobs](fila-de-jobs):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Arquivo do `TRALConfig` sem BOM | lido como ANSI | UTF-8 em todos os compiladores; um BOM de UTF-8 ou UTF-16 continua decidindo | `FileANSI := True` |
| Lista num `TStrings` pelo `Bind` | o espaço também separava (`CommaText`): `Porto Alegre, Paris` eram três itens | só a vírgula separa, e cada item perde os espaços das pontas: dois itens | — |
| Erro de um job ou de um `Check` do `TRALHealthPlugin` no `/health/ready` | a mensagem da exceção ia na saída | job: só qual falhou e quando, e a mensagem fica no `LastError` e no `OnError`; check que levanta exceção: o texto genérico do servidor (`Internal Server Error`) | `HideErrorDetails := False` no servidor do plugin de saúde |
| `ReadJob` e `Requeue` com algo que não é um Id | o store de arquivos punha o texto numa máscara e num caminho: `*`, um pedaço do Id ou `..\` alcançavam outro job ou um arquivo fora da pasta | só um Id de 32 dígitos hexadecimais (`RALIsJobId`); o resto devolve `False` | — |

No [WebModule](web-module), nos [recursos com estado](recursos-com-estado), no [Swagger](swagger) e no [SOAP](modulo-soap):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| [Sessões](sessoes) `wssMemory` do `TRALWebModule` | sem teto: cada navegador sem cookie que chegava ao `OpenSession` ganhava uma sessão guardada por `SessionTimeout` | `MaxSessions` 100000; passado, `OpenSession` levanta 6438 (`ecWebSessionLimit`), que a rota do módulo responde 503 com `Retry-After`; nenhuma sessão viva sai | `MaxSessions := 0` |
| Sessão do `TRALStatefulModule` (`mlPerSession`) | todo pedido sem cookie conhecido ganhava uma instância guardada como sessão, e no `MaxSessions` saía a parada havia mais tempo | a sessão só nasce quando o handler chama `StartSession`; um pedido sem sessão roda numa instância só dele, liberada no fim; no `MaxSessions` (10000) `StartSession` responde `False` e ninguém perde a sua | chame `StartSession` no handler que grava o estado |
| Página e JSON do `TRALSwaggerModule` | públicos (`RequireAuth` nascia `False`): o mapa de rotas e o esquema das tabelas do `TRALDBCrudModule` saíam a qualquer um | passam pela autenticação do servidor (`RequireAuth` nasce `True`; um formulário que deixou o `False` antigo, que não ia para o `.dfm`, carrega `True`); sem plugin de autenticação, continuam abertos | `RequireAuth := False` |
| `Headers` de uma operação SOAP | um nome local valia para o bloco de qualquer namespace, sem diferenciar maiúsculas: um bloco `mustUnderstand` de outro namespace passava sem ser lido | `{namespace}Nome`, diferenciando maiúsculas; um nome sozinho vale só no namespace da operação, e o bloco de outro responde `MustUnderstand` | escreva `{urn:outro}Nome` |

No [JSON-RPC](jsonrpc), no [gRPC](grpc), no [Protobuf](protobuf), no [MCP](mcp), nos
[objetos](objetos) e nos [controllers](controllers):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| `MaxBatch` do `TRALJSONRPCModule` e do `TRALJSONRPCDispatcher` | 0, sem limite: um pedido HTTP rodava quantas chamadas o lote trouxesse, e os plugins o contavam uma vez só | 1000; um lote maior é *Invalid Request* | `MaxBatch := 0` |
| Métodos de `RALJSONRPCRegisterObject` | todo método público do objeto, também os herdados (`Close`, `Show`, `Add`, `Terminate`, `AfterConstruction`... de um `TForm`, `TStringList` ou `TThread`) | só os que a própria classe do objeto declara, sem `override` de método herdado | passe em `AUpTo` a última classe ancestral sua |
| Mensagem gRPC com gzip (`TRALGrpcModule`, `TRALGrpcClient`) | só o frame comprimido era medido: poucos KB inflavam até o `RALMaxDecompressedSize` do processo | `MaxMessageSize` (4 MB) vale também depois de inflar: passou, `RESOURCE_EXHAUSTED` (no cliente, não mais `UNAVAILABLE`) | `MaxMessageSize := 0` (fica o `RALMaxDecompressedSize`) |
| `string` de proto3 e de editions com bytes que não são UTF-8 bem formado | chegava como veio | a mensagem é recusada (`Protobuf: string field with invalid UTF-8`); proto2 e `features.utf8_validation = NONE` continuam como vêm. Rode o `ralprotoc` de novo: as units geradas antes não conferem | `bytes` no `.proto` para binário |
| `Any` aninhados virando JSON | sem limite de bytes: cada `Any` guarda a própria cópia, e 100 níveis de 4 MB seguravam 400 MB ao mesmo tempo | até `RALProtoMaxNestedAnyBytes` (64 MB por thread); passou, a conversão levanta exceção | `RALProtoMaxNestedAnyBytes` maior, ou `0` |
| Tarefas do `TRALMCPServer` | sem limite: cada tarefa ganhava uma thread, a que esperava dados esperava para sempre, e as terminadas ficavam até `TaskTTL` contado da criação | `MaxTasks` 256 rodando (passou, -32603 *Too many tasks* com HTTP 503), `TaskInputTimeout` 10 min (depois, *Input timed out*), `MaxKeptTasks` 10000 terminadas, cada uma até `TaskTTL` depois do fim | `0` em cada um |
| Tarefas MCP de um mesmo usuário | até `MaxTasks` (256): um usuário autenticado podia ocupar todas | até `MaxTasksPerCaller` (32) por chamador identificado; passou, -32603 *Too many tasks* com HTTP 429. Anônimos contam só no `MaxTasks` | `MaxTasksPerCaller` maior, ou `0` |
| Dono de uma tarefa MCP | `tasks/get`, `tasks/update`, `tasks/cancel` e `subscriptions/listen` achavam a tarefa só pelo id: quem soubesse o id lia o resultado de outro usuário, respondia seus dados ou a cancelava | só a mesma identidade que a criou, e com os `Roles` da ferramenta, a encontra, também pelo resumo do `TaskStore`; para outra ela não existe (-32602), e a chave no `TaskStore` leva o dono | — |
| `requestState` do MCP (`SetState`/`State`) | só assinado: o cliente lia o que a ferramenta guardou e podia levá-lo a outra chamada ou outro usuário dentro do `StateLife` | cifrado e assinado (AES-256 com HMAC) e só serve à mesma chamada (método, nome ou URI, argumentos) e ao mesmo usuário | — |
| `AllowedOrigins` vazia no `TRALMCPModule` | aceitava a `Origin` que nomeasse o Host do pedido: com DNS rebinding a página do atacante chamava as ferramentas de um servidor em `localhost` | só páginas desta máquina (`localhost`, `127.x.x.x`, `[::1]`) e a origem do `ResourceURL`; pedido sem `Origin` passa como antes. Uma página do próprio servidor num nome público (`https://app.exemplo.com` chamando `/mcp`) recebe 403 | ponha a origem pública em `AllowedOrigins` (ou uma URL dela em `ResourceURL`) |
| Valor que não cabe no tipo, num objeto lido do corpo (também records, arrays e datasets) ou num parâmetro de controller | gravado sem erro: `1.5` ou um objeto num `Integer` viravam -1, `4294967297` virava 1, `300` num `Byte` era cortado, um ordinal fora do enum entrava | **400** com o nome do membro ou do parâmetro, e nada é gravado; `1e3` é 1000 e um `Cardinal` acima de 2.147.483.647 é lido inteiro | — |
| Char de objeto lido de JSON (`AnsiChar`, `WideChar`) | o primeiro byte ou unidade do texto: acima de #255 num `AnsiChar` ficava o byte baixo, fora do BMP num `WideChar` metade do par, de um texto longo o primeiro caractere | um caractere que cabe no tipo, senão `ERALObjectJSON` com o nome do membro; texto vazio continua #0 | — |
| Exceção de um setter ao ler o corpo, de um parâmetro de controller, de uma ferramenta em tarefa MCP ou de uma classe de mensagem protobuf | o texto da exceção ia ao cliente (mensagem do driver, nome de tabela, caminho), mesmo com `HideErrorDetails` ligado | segue o `ErrorText` do servidor: texto genérico com `HideErrorDetails` (o padrão); a tarefa MCP falha com "Internal error"; o que o RAL diz do valor (`ERALObjectJSON`) e um `ERALJSONRPCError` saem como estão | `HideErrorDetails := False`, ou levante `ERALObjectJSON` com o seu texto |
| `[FromPath]`, `[FromQuery]` e parâmetro sem atributo nos controllers; `RALReadParams` | uma query, um cabeçalho ou um cookie de mesmo nome entrava no lugar do parâmetro do caminho (um `?outro=99` preenchia um `[FromPath('outro')]` que o caminho não tem); sem atributo o parâmetro também lia um cabeçalho ou cookie do nome, e `[FromQuery]` também um campo de formulário | `[FromPath]` só o caminho, `[FromQuery]` só a query, sem atributo o caminho ou a query e depois um campo de formulário, nunca cabeçalho ou cookie (`[FromHeader]`, `[FromCookie]`); no `RALReadParams` o parâmetro do caminho vem antes | marque com `[FromHeader]` ou `[FromCookie]` o parâmetro que lia cabeçalho ou cookie; tire `[FromQuery]` de quem vem de campo de formulário |
| CSV lido para objetos | um cabeçalho que repetia uma coluna (`a,a`) não era recusado, e no Delphi cada acento do UTF-8 virava dois caracteres | o cabeçalho com coluna repetida é **400**; o texto UTF-8 chega como veio | — |

No [broker MQTT](broker-mqtt), no [gateway MQTT-SN](mqtt-sn), no [cliente MQTT](cliente-mqtt) e na [ponte REST](mqtt-rest):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Conexão antes do CONNECT | sem teto de tamanho nem de conexões por endereço; prazo fixo | `MaxConnectSize` 256 KB, `MaxPendingPerAddress` 256 (IPv4, ou IPv6 por /64), `ConnectTimeout` 30 s; o endereço passa pelos plugins no accept (inundação e rate limit contam a conexão duas vezes) | `0` em cada um |
| Usuário das `Permissions` e do `%u` | o `UserName` que o CONNECT declara | o que a autenticação provou (autenticador, `Users`, SCRAM); `UserName` diferente é recusado (0x86); sem autenticação, o usuário vazio | um autenticador, `Users`, ou um `OnConnect` que aceita o cliente: o `UserName` declarado vira o usuário (ou ponha outro em `AClient.User`) |
| Nomes em `Users` | maiúsculas não importavam | diferenciam maiúsculas | — |
| `ClientID` de uma sessão | qualquer cliente retomava, derrubava ou limpava a sessão | só o usuário dela; outro recebe 0x85 | — |
| `%u` e `%c` nas `Permissions` | o valor entrava no filtro como viesse (um ClientID `#` virava curinga) | um nível literal; valor vazio ou com `+`, `#` ou `/` deixa a regra de fora | — |
| Will do CONNECT | aceito em qualquer tópico | em tópico que o usuário não pode escrever, 0x87; com curinga ou em tópico `$`, 0x90 (no 3.1.1 a conexão fecha sem CONNACK) | — |
| Saída guardada para um cliente que não lê | sem teto | `MaxOutboxSize` 16 MB por conexão, em duas metades: a das mensagens do broker (passou, o QoS 0 é descartado e o QoS 1 e 2 esperam na fila da sessão) e a das respostas (quem manda pacotes sem ler as respostas e passa dela recebe DISCONNECT 0x97) | `MaxOutboxSize := 0` |
| Sessões, assinaturas e retidas | sem teto | `MaxSessions` 100 000, `MaxSessionsPerUser` 10 000 (os anônimos são um usuário só), `MaxSubscriptions` 10 000 por sessão, `MaxRetainedMessages` 100 000, `MaxRetainedSize` 1 GB; passou, 0x97 (na ponte REST, o retido a mais é 507) | `0` em cada um |
| Sessão do 3.1.1 sem Clean Session e do MQTT-SN 1.2 | nunca expirava; `MaxSessionExpiry` nascia 0 | dura `MaxSessionExpiry` (7 dias), que também corta o que um cliente 5.0 pede (ele fica sabendo no CONNACK) e vale para as sessões que o diário já guardava | `MaxSessionExpiry := 0` |
| Níveis de um tópico ou filtro | sem teto | `MaxTopicLevels` 256; mais é inválido (0x90, 0x8F; na ponte REST, 400) | `MaxTopicLevels := 0` (o limite do protocolo, 32 768) |
| Diário do broker (`mskFile`) | formato `01`, sem o usuário da sessão nem os identificadores de QoS 2 | formato `RALMQB02`, com os dois; um diário `01` é lido e regravado no novo, que uma versão anterior recusa | guarde uma cópia do `.broker` antes de atualizar, se puder precisar voltar de versão |
| Usuário da ponte REST | o do cabeçalho `Authorization`, mesmo sem ninguém conferir | o que um autenticador do servidor aceitou; sem autenticador, um cliente anônimo: 403 se o broker não aceita anônimos | um autenticador no servidor HTTP, ou `AllowAnonymous` no broker |
| Retido lido pela ponte REST | com o `Content-Type` do publicador | o do publicador só para JSON, texto puro, octet-stream, PNG e JPEG; o resto sai `application/octet-stream` (o original em `X-MQTT-Content-Type`); publicar em tópico `$` é 403 | — |
| CONNECT de um aparelho MQTT-SN | entrava sem credencial (o SCRAM do 2.0 era opcional) | julgado como um CONNECT por TCP (plugins, autenticadores, `Users`, `OnConnect`); o 1.2 é anônimo e só entra com `AllowAnonymous` (e sem autenticador); o 2.0 entra por `PLAIN` ou SCRAM; o `ClientID` é do usuário que o usou primeiro | `AllowAnonymous := True` para o 1.2; no cliente 2.0, um `TRALMQTTBasicAuth` em `Authentication` |
| QoS -1 do MQTT-SN | publicado sem julgar quem mandou | julgado como o usuário `QoSMinusOneUser` do gateway (vazio: anônimo, só com `AllowAnonymous`); nunca em tópico `$` | um `QoSMinusOneUser` com regra de escrita nas `Permissions` |
| Ids de tópico e fila de um aparelho MQTT-SN | sem teto | `MaxTopics` 1000 ids por sessão (o REGISTER a mais recebe congestionamento); a fila obedece ao `MaxQueuedMessages` do broker | `MaxTopics := 0` (65534, o máximo de um id) |
| Mensagens esperando a thread principal no cliente MQTT | sem teto | `MaxPendingMessages` 10000: passou, o QoS 0 novo é descartado (`DroppedMessages`); QoS 1 e 2 esperam | `MaxPendingMessages := 0` |
| `AttachSession` de uma extensão do broker | sem usuário | recebe o usuário que a autenticação provou (`''` para anônimo) e devolve nil quando o `ClientID` é de outro usuário ou um limite encheu (a sobrecarga com `AReasonCode` diz qual) | passe o usuário provado e trate o nil |
| `FollowRedirect` do cliente MQTT numa conexão TLS | seguia também um `mqtt://` ou `ws://` | só segue para outra conexão TLS; o redirecionamento em claro é ignorado e vale a lista de brokers | — |

No [e-mail](email), nos servidores [SMTP](email-servidor), [IMAP e POP3](email-caixas-servidor), no [S/MIME](email-smime), no [OpenPGP](email-openpgp) e na [verificação](email-verificacao):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Cabeçalhos de uma mensagem lida (`TRALMailMessage`) | sem teto | `MaxHeaderSize` 1 MB por bloco (o da mensagem e o de cada parte); passou, `ERALException` 6450 | `MaxHeaderSize := 0` |
| `FileName` de um anexo recebido | o nome como o remetente escreveu, com pastas | só o último componente, sem drive, caracteres de controle nem pontos e espaços no fim (`..` vira vazio), com `_` na frente de um nome de dispositivo do Windows (`CON` vira `_CON`) | `RawFileName` |
| `Valid` do S/MIME | verdadeiro sem `TrustedCertificates` (bastava a assinatura conferir); o `From` não contava | exige `ChainTrusted` (logo, `TrustedCertificates`) e um `From` (ou `Sender`) que o certificado nomeia (`FromMatches`) | — |
| `CertificateValid` do S/MIME | julgado na data `signingTime` que o assinante escreve | julgado agora | — |
| `ChainTrusted` do S/MIME | qualquer certificado que nomeasse o emissor e conferisse servia de elo | só autoridades que podem emitir (`basicConstraints` cA, `keyCertSign`, `pathLenConstraint`); o assinante precisa poder assinar e-mail (emailProtection quando há `extKeyUsage`) | confie diretamente no certificado do assinante (o de `RALCreateCertificate`, serverAuth, só assim) |
| Chave importada no `KeyRing` do OpenPGP | user ID, subchave e revogação entravam sem conferir a autoassinatura | só o que a autoassinatura confere; subchave que assina precisa da assinatura de volta (0x19) | — |
| Pacote comprimido do OpenPGP | sem teto próprio; comprimido dentro de comprimido aceito | `MaxDecompressedSize` 256 MB e um pacote comprimido por mensagem; passou, `ERALOpenPGP` 6451 | `MaxDecompressedSize := 0` (fica o `RALMaxDecompressedSize`) |
| `ShouldReject` do DMARC sem um `From` que dê para julgar (nenhum, dois, endereço sem domínio, cabeçalho acima de 1 MB) | DMARC `none`: a mensagem era entregue | `permerror`, `DMARCDisposition` `dmpReject` e `ShouldReject` verdadeiro (RFC 7489 6.6.1); vários endereços no `From` julgam cada domínio, até `MaxAuthorDomains` (4), fica o pior; um `From` com mais domínios de autor é `permerror` com `dmpReject`, sem consulta DNS | aumente `MaxAuthorDomains` (abaixo de 1 vale 1) |
| Conexão dos servidores SMTP, IMAP e POP3 cujas respostas não andam (o cliente parou de ler) | ficava aberta; o SMTP guardava as respostas sem teto | `SendTimeout` 5 minutos fecha, também depois da última resposta; com 1 MB de respostas esperando, o servidor para de ler a conexão (o SMTP como o IMAP e o POP3) | `SendTimeout := 0` |
| `IDLE` do IMAP | não obedecia ao `CommandTimeout` | 30 minutos sem byte nenhum nos dois sentidos (`CommandTimeout`) fecham também o IDLE (RFC 2177; os programas de e-mail o renovam a cada 29) | aumente `CommandTimeout` |
| AUTH recusados no servidor SMTP | sem teto por conexão | `MaxAuthFailures` 10: `421` e a conexão fecha (IMAP e POP3 já fechavam em 10; agora é a mesma propriedade) | `MaxAuthFailures := 0` |
| `SEARCH` do IMAP | sem teto | 256 níveis de aninhamento e 1000 chaves; acima, `BAD` | — |
| Login com token nos servidores SMTP, IMAP e POP3 (`PasswordIsToken`, `XOAUTH2`, `OAUTHBEARER`) | o token aceito valia para o usuário que o cliente desse | o usuário do login (e o `user=`/`a=` do cliente, quando vem) tem de ser, byte a byte, o valor da claim `TokenUserClaim` do token, `email` de fábrica (sem a claim, ou com `email_verified` falso, o `sub`); token que não nomeia ninguém não entra | caixas com o nome do `sub` de tokens que também têm `email`: `TokenUserClaim := 'sub'` |
| Nomes em `Users` dos servidores de e-mail | maiúsculas não importavam | diferenciam maiúsculas (`Ana` e `ana` são usuários e caixas diferentes; `alice=senha` não aceita `Alice`) | — |
| Login por senha ou token dos clientes [SMTP](email-envio), [IMAP e POP3](email-caixa) sem TLS (PLAIN, LOGIN, USER/PASS, XOAUTH2, OAUTHBEARER) | o segredo ia em claro, também quando quem está no caminho apagava o `STARTTLS` (`msStartTLSIfOffered`) | `ERALException` 6453 (`ecMailAuthNeedsTLS`) antes de mandar qualquer coisa; SCRAM-SHA-256 continua entrando sem TLS | `AllowPlainAuthWithoutTLS := True` |
| Linha que o servidor manda aos clientes SMTP, IMAP e POP3 | sem teto | `MaxLineLength` 16 MB (no IMAP, com os literais guardados em memória; no SMTP, também a resposta inteira de várias linhas); passou, a conexão fecha com `ERALException` 6452 | `MaxLineLength := 0` |
| Endereço do envelope em `Send`, `SendRaw` e na fila com CR, LF, `<`, `>` ou fora da sintaxe do RFC 5321 | ia ao servidor como estava (um `a@b.com>` + quebra de linha + `RCPT TO:` virava outro destinatário) | `ERALException` 6454 (`ecMailBadAddress`) antes de qualquer comando; UTF-8 vale | — |

No [chatbot](chatbot), nos seus canais e no [LiveBindings](livebindings):

| O quê | Antes | Agora | Para voltar |
|---|---|---|---|
| Quadro recebido pelo [WhatsApp Web](chatbot-whatsapp-web) (`RALWhatsAppBinary`) | o leitor de nós era recursivo sem limite (três bytes por nível num quadro de até 16 MB) e um quadro comprimido era inflado inteiro | `RALWhatsAppMaxNodeDepth` 256 níveis e `RALWhatsAppMaxInflatedSize` 64 MB (conferido enquanto infla); um quadro acima é recusado sozinho, a conexão continua | `0` em cada um (fica o `RALMaxDecompressedSize`) |
| Pedido de reenvio (*retry receipt*) no WhatsApp Web | o atributo `recipient` valia viesse de quem viesse: um contato que soubesse o id de uma mensagem mandada a outra pessoa a recebia cifrada para si | o `recipient` só vale vindo de outro aparelho da própria conta; senão a conversa é a do remetente | — |
| `gvIPList` do [canal de gateway](chatbot-gateway) | com `IPHeader`, julgava o primeiro endereço de um cabeçalho como `X-Forwarded-For`, que o chamador escreve: atrás do `proxy_add_x_forwarded_for` do nginx qualquer cliente passava mandando um endereço permitido na frente | julga o endereço que o servidor vê (`ClientInfo.IP`); `IPHeader` saiu, e um formulário que ainda a tenha não carrega | ligue ao servidor um `TRALForwardedPlugin` com o proxy em `TrustedProxies` |
| Para onde o [Teams](chatbot-teams) manda o token do robô | ia com qualquer anexo cujo endereço tivesse `.trafficmanager.net` (até no caminho ou na query), e `MediaHosts` aceitava todo `*.trafficmanager.net`, que qualquer assinante do Azure cria | só aos conectores de `ServiceHosts` (host inteiro ou fim de nome); a resposta a um `serviceUrl` fora deles falha sem ser enviada, e o anexo fora deles é baixado sem o token | ponha o host do emulador ou do conector de teste em `ServiceHosts` |
| JWT de uma atividade do Teams | sem o claim `serviceurl` valia o `serviceUrl` que o corpo (sem assinatura) dissesse, e o endosso da chave era pulado para o canal `emulator`; um `kid` desconhecido buscava as chaves pela rede a cada pedido | o claim `serviceurl` é obrigatório e igual ao da atividade, o endosso vale para todo canal; as chaves são buscadas no máximo a cada 5 minutos (30 s sem nenhuma carregada), uma busca por vez | — |
| Arquivo baixado por um canal (Teams, Slack, Discord, Meta, gateway, Telegram) | lido inteiro na memória antes de comparar o `MaxDownloadSize`; só o primeiro endereço era conferido contra os hosts, e o cliente seguia redirecionamentos para qualquer lugar levando o token; cada chamada do canal esperava a anterior, um download de 100 MB inclusive | para no `MaxDownloadSize` enquanto chega, num cliente só dele; cada redirecionamento passa pela lista de hosts (sem trocar de esquema, a não ser de http para https), e o token e os cabeçalhos só vão à primeira origem | — |
| Fila de saída de um canal (`TRALChatBot.MaxQueued`, `TRALChatOutbox.MaxPending`) | sem teto: uma plataforma que parou de responder enchia a memória | 100000 mensagens esperando; passou, `Send`, `Reply` e `SendWait` levantam `ERALChatError` e a mensagem não entra | `MaxQueued := 0` |
| Chaves do `TRALChatStore` (sessões, eventos já vistos, conversas lembradas) | maiúsculas não importavam: dois ids que diferiam só na caixa dividiam uma entrada | diferenciam maiúsculas, como os ids das plataformas; uma chave procurada noutra caixa não é achada | escreva as suas chaves sempre na mesma caixa |
| Campo `integer` do `TRALJSONBindSourceAdapter` | 32 bits: um valor acima de 2^31 (data Unix em milissegundos, id de 64 bits) era cortado, e o valor cortado voltava ao JSON | 64 bits (`Int64`) | — |

## Units que mudaram de nome

| 1.x | 2.0 | Precisa mexer? |
|---|---|---|
| `RALDBTypes` | `RALStorageTypes` | não: `RALDBTypes` continua existindo e avisa que é obsoleta |
| `RALIndyRegister`, `RALSynopseRegister`... | `RALIndyReg`, `RALSynopseReg`... | só se você citava a unit de registro |
| `raldbregister` | `RALDBReg` | idem |
| `RALDBFireDACLinkReg`, `RALDBZeosLinkReg`, `RALDBSQLDBLinkReg` | `RALDBFireDACReg`, `RALDBZeosReg`, `RALDBSQLDBReg` | idem |
| `RALBSONReg`, `RALXMLReg`, `RALSOAPReg` | `RALStorageBSONReg`, `RALModuleXMLReg`, `RALModuleSOAPReg` | idem |

No Lazarus, um projeto que tem a unit do pacote no `uses` do `.lpr`
(`raldbzeoslink`, `raldbsqldblink`...) troca pelo nome novo do pacote
(`raldbzeospackage`, `raldbsqldbpackage`...).

## Seus pacotes e projetos

- **Pacote seu que exige `PascalRALDsgn` só para usar o RAL:** troque por
  `PascalRAL`. Na 2.0 o `PascalRALDsgn` é `{$DESIGNONLY}` e exige o `designide`.
  O compilador **não avisa** nada; o problema aparece em runtime, num programa
  compilado com pacotes de runtime, que passa a precisar do
  `PascalRALDsgn.bpl` e do `designide.bpl` (que não pode ser distribuído).
  Exija o `designide` só no pacote que registra componentes na IDE.
- **Pacote seu que exige um pacote renomeado** (`RALDBFireDACLink`,
  `RALBSONStorage`...): não compila até trocar pelo nome novo da tabela.
- **Projeto do Lazarus:** acrescente os pacotes novos que guardam as units que
  ele usa (por exemplo `ralpluginauthpackage` para `RALAuthentication`,
  `ralstoragepackage` para `RALStorageBIN`, `ralmodulewebpackage` para
  `RALWebModule`). No Delphi, sem pacotes de runtime, basta o *library path*.
- **Formulários:** abrem como antes, desde que o pacote novo esteja instalado (o
  `.dfm` guarda a classe, não o pacote). Sem ele, a IDE avisa que a classe não
  foi encontrada. As propriedades do servidor que viraram plugins são outra
  mudança, explicada em [Atualizar de versão](atualizacao#12--20-).

## Erros comuns

| Mensagem | Causa | O que fazer |
|---|---|---|
| `Required package 'RALDBFireDACLink' not found` (ou outro nome antigo) | o `.dpk`/`.dproj` ainda cita o nome da 1.x | troque pelo nome novo da tabela |
| `Class TRALServerJWTAuth not found` ao abrir o formulário | `RALPluginAuthPackage` não instalado | instale o pacote (vale o mesmo para storage, Web e Swagger) |
| `F2613 Unit 'RALServer' not found` | *library path* da 1.x (`base`, `utils`) | troque pelas pastas da 2.0 |
| no Lazarus, `Can't find unit RALAuthentication` | o projeto não exige o pacote novo | *Project Inspector > Add > New Requirement* |
| o `SynopseRAL` da 2.0 não compila com o mORMot2 que servia à 1.2 | a 1.2 só aceita o mORMot2 2.4 stable; a 2.0 usa outro commit, que o instalador fixa | deixe o instalador baixar o mORMot2 da 2.0: ele não mexe na cópia da 2.4 stable, que continua servindo os projetos que ficam na 1.2 |
| o instalador recusa: "nenhum motor escolhido" | nenhum pacote de `Engine` marcado | marque ao menos um motor: o RAL não funciona sem um |

## Veja também
- [Atualizar de versão](atualizacao)
- [Instalação manual no Delphi](instalacao_delphi)
- [Instalação manual no Lazarus](instalacao_lazarus)
