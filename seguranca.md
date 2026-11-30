[Home](home) \> Segurança para produção
# Segurança para produção

> Delphi e Lazarus · Nível: intermediário

**Em uma frase:** a lista do que ligar antes de pôr um servidor RAL na internet.

Até a 1.2 quase tudo vem **desligado** para não mudar o comportamento de quem
atualiza, e ligar é com você; lá são propriedades do servidor. Na `2.0 🚧` são
[plugins](plugins), e os limites de proteção nascem **ligados**, com folga (a coluna
da 2.0 diz quais); cada um se desliga com `0`.

## A lista

| # | O quê | Até a 1.2 | A partir da `2.0 🚧` |
|---|---|---|---|
| 1 | **HTTPS** | [HTTPS](https) | igual, ou o [certificado automático](certificado-automatico) |
| 2 | **Login** nas rotas que não são públicas | `Authentication` ([Autenticação](autenticacao)) | igual |
| 3 | **Não mostrar o texto do erro** num 500 (pode ter nome de tabela e SQL) | `HideErrorDetails := True` (`1.2`) | ligado: `HideErrorDetails` nasce `True` (antes, `False`); `DeveloperMode` mostra a exceção só aos `DeveloperIPs` |
| 4 | **Cabeçalhos de segurança** | `SecurityHeaders := [rshContentTypeOptions, rshFrameOptions, rshReferrerPolicy, rshStrictTransport]` (`1.2`) | `TRALSecurityHeadersPlugin.Headers` |
| 5 | **CORS** só para as origens que você conhece | `CORSOptions.AllowOrigin := 'https://meusite.com.br'` | `TRALCORSPlugin.Options.AllowOrigin`; a rota tem de aceitar OPTIONS (`.Allow([amGET, amOPTIONS])`), senão o preflight é 404 |
| 6 | **Força bruta**: bloquear o IP depois de N senhas erradas | `Security.Options := [rsoBruteForceProtection]`, `Security.BruteForce` | `TRALBruteForcePlugin` (`MaxTry`, `ExpirationTime`) |
| 7 | **Flood**: recusar quem pede rápido demais | `rsoFloodProtection`, `Security.FloodTimeInterval` | `TRALFloodPlugin.Interval` |
| 8 | **`../` no caminho** | `rsoPathTransvBlackList` | `TRALPathTraversalPlugin`; e o `FixRoute`, por onde passa todo caminho, resolve `.` e `..` como a RFC 3986 (`/a/../b` é `/b`, nada sobe acima de `/`) |
| 9 | **Tamanho máximo do pedido** | `MaxRequestSize` (bytes) | `TRALLimitsPlugin.MaxRequestSize` |
| 10 | **Compressão-bomba** (1 MB que vira 1 GB) | `RALMaxDecompressedSize := 512 * 1024 * 1024` (unit `RALCompress`) | ligado: `RALMaxDecompressedSize` nasce em 1 GB (`RALDefaultMaxDecompressedSize`); abaixe para o tamanho do seu maior corpo, ou `0` para desligar. Vale para toda descompressão do processo: corpo de pedido (que todo servidor infla pelo `Content-Encoding` antes da autenticação), resposta lida em pedaços, gRPC, OpenPGP |
| 11 | **Banco pela rede**: aprovar cada SQL | `TRALDBModule.OnValidateSQL` | ligado: sem `OnValidateSQL`, o SQL do cliente é recusado (403), também no `TRALFDConnection`; `AllowAnySQL := True` volta ao 1.x |
| 12 | **Arquivos**: servir só a pasta certa | `TRALWebModule.DocumentRoot`, `BlockedExtensions`, `FollowLinks := False` | igual |
| 13 | **Fila** de pedidos, para não cair com pico | — | `TRALConcurrencyPlugin` ([Desempenho](desempenho)) |
| 14 | **Registrar os erros** | evento `OnServerError` do servidor | igual |
| 15 | **XML que chega** (SOAP, storage XML) | — | os limites de `ReaderOptions`/`Options` ([XML](xml)), também nas entidades de parâmetro e nos atributos padrão do DTD; no SOAP o `DOCTYPE` é sempre recusado, antes de ser lido, e um bloco `mustUnderstand` só passa se a operação o nomeia em `Headers` pelo namespace e nome (`{urn:x}Nome`) |
| 16 | **JSON aninhado sem fim** (um Bearer de cem mil `[`) | — | ligado: todo `ParseJSON`/`LoadFromStream` para em `RALJSONDefaultMaxDepth` (512) níveis, o BSON em `RALBSONDefaultMaxDepth`; `MaxDepth := 0` desliga, e mesmo assim liberar e escrever a árvore não usam a pilha |
| 17 | **Parâmetro da rota sombreado** por cabeçalho, cookie, campo ou query de mesmo nome | — | automático: `ParamByName('id')` devolve o `:id` que a restrição da rota conferiu; `TRALParam.FromRoute` diz se um param veio do caminho |
| 18 | **A página de status contando a versão** | — | automático: `/` responde só "Server OnLine"; quem quer o motor na página usa `%ralengine%` no próprio `ServerStatus` |
| 19 | **Slowloris no balanceador**: o cabeçalho chega um byte por vez | — | [`TRALBalancer`](balanceador-dedicado): `HeaderTimeout` conta do primeiro byte e não renova a cada leitura; `MaxConnections` nasce em 10000 (`0` desliga) |
| 20 | **IPv6 rotativo** contra força bruta, flood e rate limit (um `/64` tem endereços sem fim) | — | ligado: os três contam por prefixo (`IPv6Prefix` 64, `IPv4Prefix` 32); força bruta e flood guardam no máximo `MaxEntries` (100000) clientes, e sai o visto há mais tempo |
| 21 | **Cache de respostas enchido** por query aleatória | — | ligado: `TRALResponseCachePlugin.MaxEntries` 10000 e `MaxCacheSize` 64 MB por processo; `KeyParams` na rota deixa os outros params fora da chave; a chave leva esquema, host, nomes e valores codificados |
| 22 | **DTLS como amplificador UDP** (a origem forjada recebe a cadeia de certificados) | — | automático: o servidor DTLS responde `HelloVerifyRequest` até o ClientHello voltar com o cookie do endereço; o gateway [MQTT-SN](mqtt-sn) não guarda nada antes disso, e com o cookie de volta o endereço passa pelas listas do servidor (lista negra, inundação) |
| 23 | **`..` codificado**, que escapa do item 8 | — | automático: o balanceador responde 400 a segmento `.` ou `..` cru, em `%2e` ou depois de `\`; o `TRALPathTraversalPlugin` recusa as formas codificadas |
| 24 | **WebSocket aberto por outro site** com os cookies do usuário (CSWSH) | — | automático: rota [WebSocket](websocket) atrás de autenticação, com `AllowedOrigins` vazio, aceita só a própria origem; `*` aceita todas |
| 25 | **Slowloris no Indy e no fpHTTP**: conexões abertas que não mandam nada | — | ligado: `SessionTimeout` (30 s) fecha a conexão calada; `MaxConnections` nasce em 1000 (`0` desliga). Ver "Indy e fpHTTP" abaixo |
| 26 | **`Content-Length` enorme no fpHTTP** (reservar memória que o corpo nunca vai ocupar) | — | automático: o corpo é lido conforme chega; acima do teto (o `MaxRequestSize` do `TRALLimitsPlugin`, senão `RALMaxRequestBody`, 1 GB), 413 sem ler |
| 27 | **Porta do [FastCGI](fastcgi), do [SCGI ou do uwsgi](scgi-uwsgi) aberta para a rede**: quem conecta diz o IP do cliente e se veio por HTTPS | — | ligado: escuta em `127.0.0.1` e só aceita os servidores web de `AllowedPeers` (vazio = esta máquina) |
| 28 | **Certificado emitido para outro nome** aceito pelo cliente | — | `svAlways` e `ACert.Trusted` conferem também o nome do host, em todos os motores ([HTTPS no cliente](https-cliente-ral)) |
| 29 | **Senha e cookies levados a outro site** por um redirect | — | automático: Indy, fpHTTP e netHTTP não levam o `Authorization` nem os cookies da aplicação para outra origem |
| 30 | **Função do sistema pela rota de [procedures](stored-procedures)** (`pg_catalog.query_to_xml` roda qualquer SQL) | — | automático: com `Schemas` vazio nenhum esquema do sistema é alcançado e nenhum nome com esquema passa (`proc/public.total` é 404; `proc/total` acha pelo `search_path`); liste o esquema para alcançá-lo |
| 31 | **Filtro ou `_sort` em coluna escondida** na [Data API](dbware-recursos) (adivinhar o valor pelo filtro) | — | automático: só colunas que o recurso deixa ler; `HiddenFields`, colunas fora de `Fields` e o `TenantField` dão 400 |
| 32 | **Corpo gigante** guardado pelo motor antes de o RAL julgar o pedido (multipart de vários GB no Sagui, STDIN do FastCGI sem `CONTENT_LENGTH`) | — | ligado: `RALMaxRequestBody` (1 GB) ou o `MaxRequestSize` do `TRALLimitsPlugin`, aplicado enquanto o corpo chega |
| 33 | **Resposta sem fim** de um servidor malicioso ou de um backend do proxy | — | ligado: `TRALClient.MaxResponseSize` (1 GB) |
| 34 | **Cabeçalhos HPACK que incham** (um byte vira uma entrada inteira da tabela) no HTTP/2 | — | ligado: `TRALNgHttp2Server.MaxHeaderListSize` (64 KB), 431 |
| 35 | **Cliente de endereço desconhecido tomado por local** no mORMot2 (a white list com o loopback o liberava) | — | automático: o IP fica vazio, nunca `127.0.0.1` |
| 36 | **Texto da exceção no 500 do UniGUI** (falha fora do handler: plugin, compressão, escrita) | — | automático: segue o `HideErrorDetails`, como no Indy |
| 37 | **Texto do erro de um job ou de um check no `/health/ready`** do [agendador](agendador) ou do [plugin de saúde](operacao) (host, usuário de banco, caminho, numa rota pública) | — | ligado: com `HideErrorDetails` a saída diz só qual job falhou e quando, e a de um check que levanta exceção traz o texto genérico do servidor |
| 38 | **Id de job vindo do pedido** em `ReadJob`/`Requeue` da [fila de jobs](fila-de-jobs) (`*` ou `..\` alcançavam outro job ou um arquivo fora da pasta) | — | automático: só um Id de 32 dígitos hexadecimais (`RALIsJobId`) é aceito |
| 39 | **Usuário declarado no CONNECT** do [broker MQTT](broker-mqtt) (um token de `sensor1` com `UserName` `admin`), **sessão de outro usuário tomada pelo `ClientID`**, ou `%u`/`%c` com curinga (um ClientID `#`, o CVE-2017-7650 do Mosquitto) | — | automático: as `Permissions` julgam o usuário provado (`UserName` diferente é 0x86), o `ClientID` é do usuário da sessão (0x85 para outro), também depois de um reinício (o diário guarda o usuário), e `%u`/`%c` valem só como nível literal |
| 40 | **Will em tópico que o usuário não pode escrever** (ou com curinga, ou em `$`) no broker MQTT | — | automático: recusado já no CONNECT (0x87; 0x90) |
| 41 | **Conexões que nunca mandam o CONNECT** no broker MQTT, ou CONNECT gigante | — | ligado: `MaxConnectSize` (256 KB), `MaxPendingPerAddress` (256), `ConnectTimeout` (30 s); endereço da lista negra fechado no accept |
| 42 | **Retido servido como página** pela [ponte REST](mqtt-rest) (quem publica escolhe `text/html`, e a página sai da origem do servidor HTTP) | — | automático: tipo fora da lista segura sai `application/octet-stream`, com `X-Content-Type-Options: nosniff`; tópico `$` é 403 |
| 43 | **Aparelho [MQTT-SN](mqtt-sn) que entra sem login**, toma o `ClientID` de outro usuário, ou **QoS -1 de origem forjada** (um datagrama UDP não prova quem mandou) | — | automático: o CONNECT é julgado como um CONNECT por TCP (o 1.2 é anônimo e só entra com `AllowAnonymous`; o 2.0 entra por `PLAIN` ou SCRAM); o QoS -1 é julgado como o usuário `QoSMinusOneUser` (vazio: anônimo), nunca em tópico `$`. Na porta UDP comum a senha PLAIN errada não conta na força bruta (a origem não é provada): senha pela `DTLSPort` ou SCRAM |
| 44 | **Gateway MQTT-SN enchido** por aparelhos, ids de tópico ou fila | — | ligado: `MaxClients` (1000), `MaxTopics` (1000 ids por sessão) e o `MaxQueuedMessages` do broker |
| 45 | **Senha do [cliente MQTT](cliente-mqtt) em claro** depois de um redirecionamento do broker (`FollowRedirect` para `mqtt://` ou `ws://`) | — | automático: de uma conexão TLS o cliente só segue para outra TLS |
| 46 | **Cliente MQTT inundado** por um broker mais rápido que a thread principal | — | ligado: `MaxPendingMessages` (10000); passou, o QoS 0 é descartado e o QoS 1 e 2 esperam |
| 47 | **Cabeçalho de [e-mail](email) sem fim** (de qualquer tamanho, guardado por quem lê a mensagem: POP3, IMAP, S/MIME, OpenPGP, um `OnMessage`) | — | ligado: `TRALMailMessage.MaxHeaderSize` (1 MB por bloco de cabeçalhos), erro 6450 |
| 48 | **Nome de anexo que sai da pasta** (`..\..\x.exe`, um drive, caracteres de controle) | — | automático: `FileName` é só o último componente; o nome como veio fica em `RawFileName` |
| 49 | **Assinatura [S/MIME](email-smime) de qualquer um** (certificado autoassinado com o e-mail de outro, ou emitido por quem não é autoridade, ou mensagem reenviada com outro `From`) | — | automático: `Valid` exige `TrustedCertificates`, uma cadeia de autoridades que podem emitir, um certificado para e-mail, válido agora, e um `From` que o certificado nomeia (`FromMatches`) |
| 50 | **Chave [OpenPGP](email-openpgp) adulterada** (user ID, subchave ou revogação sem autoassinatura que confere) ou **pacote comprimido-bomba** | — | automático: só entra o que a autoassinatura confere; ligado: `MaxDecompressedSize` (256 MB), um pacote comprimido por mensagem, erro 6451 |
| 51 | **`From` forjado que o DMARC não julgava** (sem `From`, dois, vários domínios, ou numa forma que o leitor aceita e o verificador não) | — | automático: o [verificador](email-verificacao) lê o cabeçalho como o `TRALMailMessage`; autor ilegível é `permerror` e `ShouldReject`; ligado: `MaxAuthorDomains` (4 domínios de autor; acima, `permerror` sem consulta DNS) |
| 52 | **Broker MQTT enchido** por um cliente que não lê, sessões persistentes que ninguém retoma, assinaturas ou retidas | — | ligado: `MaxOutboxSize` (16 MB: metade para as mensagens do broker, metade para as respostas), `MaxSessions` (100 000), `MaxSessionsPerUser` (10 000), `MaxSubscriptions` (10 000 por sessão), `MaxRetainedMessages` (100 000), `MaxRetainedSize` (1 GB), `MaxSessionExpiry` (7 dias) |
| 53 | **Tópico de milhares de níveis** no broker MQTT (a pilha estourava) | — | ligado: `MaxTopicLevels` (256); as árvores de tópicos são percorridas sem recursão |
| 54 | **Token de um usuário abrindo a caixa de outro** nos servidores [SMTP](email-servidor), [IMAP e POP3](email-caixas-servidor) (o token do bob num `LOGIN alice`) | — | automático: o usuário do login tem de ser, byte a byte, o da claim `TokenUserClaim` do token (`email` de fábrica; sem ela, o `sub`), token que não nomeia ninguém não entra, e `Users` diferencia maiúsculas |
| 55 | **Servidor de e-mail preso** por quem não lê as respostas, por logins errados em série, por uma linha de comando sem fim ou por um `SEARCH` gigante | — | ligado: `SendTimeout` (5 minutos), leitura parada com 1 MB de respostas esperando, linha de comando de até 256 KB no IMAP e 2 KB no POP3 (acima, `BYE`/`-ERR` na hora e a conexão fecha), `MaxAuthFailures` (10), `SEARCH` com 256 níveis e 1000 chaves, `IDLE` dentro do `CommandTimeout` (30 minutos) |
| 56 | **Senha do cliente de [e-mail](email-envio) em claro** quando quem está no caminho apaga o `STARTTLS` da resposta, ou **servidor impostor** que dá o SCRAM por bom sem conhecer a senha | — | automático: sem TLS, PLAIN, LOGIN, USER/PASS, XOAUTH2 e OAUTHBEARER levantam 6453 antes de mandar (`AllowPlainAuthWithoutTLS` para rede interna); o SCRAM exige a assinatura `v=` do servidor |
| 57 | **Servidor de e-mail que manda bytes sem fim de linha** aos clientes SMTP, IMAP e POP3 | — | ligado: `MaxLineLength` (16 MB, também a resposta inteira de várias linhas do SMTP), erro 6452 |
| 58 | **Destinatário a mais injetado pelo endereço** (`a@b.com>` + quebra de linha + `RCPT TO:` vindo de um formulário) | — | automático: `Send`, `SendRaw` e a fila recusam com 6454 um endereço com CR, LF, `<`, `>` ou fora do RFC 5321 |
| 59 | **Memória enchida por sessões** de visitantes sem cookie (um script que nunca devolve o cookie) no [WebModule](web-module) e nos [recursos com estado](recursos-com-estado) | — | ligado: `TRALWebModule.MaxSessions` (100 000 sessões em memória; o navegador novo recebe 503 e ninguém perde a sua); automático: o `TRALStatefulModule` só guarda sessão quando o handler chama `StartSession`, e o `MaxSessions` dele (10 000) não descarta sessão viva |
| 60 | **Lote [JSON-RPC](jsonrpc) sem fim** (um pedido HTTP com milhares de chamadas, que os plugins contam uma vez só: um login tentado mil vezes por pedido) ou **métodos da RTL chamáveis pela rede** (`Close`, `Terminate`... de um objeto registrado por RTTI) | — | ligado: `MaxBatch` (1000); automático: `RALJSONRPCRegisterObject` só expõe os métodos que a própria classe declara (`AUpTo` para os ancestrais seus) |
| 61 | **gzip-bomba no [gRPC](grpc)** (poucos KB que inflam até o limite do processo) ou **`grpc-status` forjado** no frame de trailers do gRPC-Web por um valor vindo do pedido | — | ligado: `MaxMessageSize` (4 MB) vale depois de inflar, `RESOURCE_EXHAUSTED`; automático: CR, LF e NUL no valor de um trailer viram espaço, e `AddTrailer` recusa `grpc-status`, `grpc-message` e nomes que não são token HTTP |
| 62 | **`Any` dentro de `Any` sem fim** no [Protobuf](protobuf) (recursão sem limite no `ToJSON` e no leitor de JSON; 100 níveis de 4 MB seguravam 400 MB ao virar JSON) ou **`string` que não é UTF-8** | — | ligado: `RALProtoMaxNestedAnyBytes` (64 MB por thread) para os bytes dos `Any` aninhados que viram JSON; automático: os `Any` aninhados dividem o `MaxDepth` do leitor que os trouxe (100); a `string` de proto3 e de editions com UTF-8 malformado recusa a mensagem (rode o `ralprotoc` de novo) |
| 63 | **Threads sem fim nas tarefas [MCP](mcp)** (um cliente abre tarefas e as deixa esperando dados para sempre, ou um só usuário ocupa todas) ou **tarefa e estado de outro usuário** (quem soubesse o id de uma tarefa lia o resultado, respondia ou cancelava; o `requestState` só assinado era lido e reaproveitado) | — | ligado: `MaxTasks` (256, -32603 com HTTP 503), `MaxTasksPerCaller` (32 por chamador identificado, HTTP 429), `TaskInputTimeout` (10 min), `MaxKeptTasks` (10000); automático: a tarefa só existe para quem a criou e com os `Roles` da ferramenta, também pelo `TaskStore`, e o estado é cifrado e assinado (AES-256 com HMAC) e só serve à mesma chamada e ao mesmo usuário |
| 64 | **DNS rebinding contra um servidor MCP local** (a página do atacante põe o próprio nome na `Origin` e no Host) | — | automático: `AllowedOrigins` vazia aceita só páginas desta máquina e a origem do `ResourceURL`, nunca o Host que o pedido diz (uma página do próprio servidor num nome público precisa da sua origem em `AllowedOrigins` ou em `ResourceURL`) |
| 65 | **Texto da exceção fora do 500**: o 400 de um setter ao ler um [objeto](objetos), o de um parâmetro de [controller](controllers), a tarefa [MCP](mcp) que falhou e a classe de mensagem do [gRPC](grpc) mostravam a mensagem (driver, tabela, caminho) mesmo com `HideErrorDetails` | — | automático: seguem o `ErrorText` do servidor; só o que o RAL diz do valor (`ERALObjectJSON`) sai como está |
| 66 | **Cabeçalho, cookie ou query no lugar do parâmetro do caminho** num [controller](controllers) ou no `RALReadParams` (o valor que as restrições da rota conferiram era trocado por outro de mesmo nome) | — | automático: `[FromPath]` só lê o caminho, `[FromQuery]` só a query, e nenhum parâmetro lê cabeçalho sem `[FromHeader]` nem cookie sem `[FromCookie]` |
| 67 | **Valor fora do tipo gravado sem erro** num objeto lido do corpo ou num parâmetro de controller (`1.5` num `Integer` virava -1, que costuma querer dizer "sem limite"; `300` num `Byte` era cortado, um caractere acima de #255 num `AnsiChar` ficava só com o byte baixo) | — | automático: **400** com o nome do campo, e nada é gravado; um `AnsiChar`/`WideChar` recebe um caractere que cabe no tipo |
| 68 | **Quadro do [WhatsApp Web](chatbot-whatsapp-web) que estoura a pilha ou a memória** (milhares de níveis de nós, ou um quadro comprimido que infla sem fim), **mensagem de outra conversa pedida por um contato** (retry receipt com o `recipient` de outra pessoa) ou **reconexão a cada nó malformado** | — | ligado: `RALWhatsAppMaxNodeDepth` (256) e `RALWhatsAppMaxInflatedSize` (64 MB); automático: o `recipient` só vale vindo de um aparelho da própria conta, os contadores de reenvio têm teto (4096) e validade (1 h), e um nó que falha é recusado sozinho |
| 69 | **Lista de IPs do [canal de gateway](chatbot-gateway) burlada** por um `X-Forwarded-For` que o próprio chamador escreve (`IPHeader`) | — | automático: `gvIPList` julga o endereço que o servidor vê; `IPHeader` saiu (atrás de proxy, um `TRALForwardedPlugin` com `TrustedProxies`) |
| 70 | **Token do robô do [Teams](chatbot-teams) mandado a outro host** (um anexo ou `serviceUrl` em qualquer `*.trafficmanager.net`) ou **atividade com `serviceUrl` forjado** (token sem o claim `serviceurl`, canal `emulator` sem endosso), e **busca das chaves a cada pedido** com um `kid` desconhecido | — | automático: o token só vai aos conectores de `ServiceHosts`; o claim `serviceurl` é obrigatório e igual ao da atividade, o endosso vale para todo canal, e as chaves são buscadas no máximo a cada 5 minutos, uma busca por vez |
| 71 | **Download de um canal de [chatbot](chatbot) sem teto real ou levado a outro host** (o arquivo inteiro na memória antes do `MaxDownloadSize`; um redirecionamento a qualquer lugar levando o token) | — | ligado: `MaxDownloadSize` vale enquanto o arquivo chega; automático: cada redirecionamento passa pela lista de hosts do canal, e o token e os cabeçalhos só vão à primeira origem |
| 72 | **Memória enchida pela fila de saída do [chatbot](chatbot)** quando uma plataforma para de responder | — | ligado: `MaxQueued` (100 000 mensagens esperando); passou, `Send`, `Reply` e `SendWait` levantam `ERALChatError` |
| 73 | **Rota mudada ou tirada com o servidor rodando** (um pedido em andamento lia a rota liberada, a lista realocada ou o caminho no meio da troca: memória liberada) | — | automático: os pedidos leem `Routes.Live`, um retrato publicado que nunca muda; com o servidor ativo as rotas só crescem, e mudar ou tirar uma rota no ar levanta `ecRouteInUse` (1078) ([Rotas com o servidor rodando](rotas#rotas-com-o-servidor-rodando)) |
| 74 | **Memória enchida pelo [log](operacao)** com o console pausado (o QuickEdit do Windows) ou o disco parado | — | ligado: o console e o arquivo são escritos por uma thread do log, e `TRALLogPlugin.MaxQueuedSize` (8 MB) limita as linhas esperando; passou, a linha é descartada e contada em `DroppedLines` |
| 75 | **Listas de proteção lentas sob muitos endereços** (força bruta, flood, sessões web: cada endereço novo deslocava meia lista ordenada e, numa tabela cheia, varria uma faixa inteira atrás da entrada mais velha, tudo sob a trava) | — | automático: `TRALStringListSafe` é um mapa por `RALKeyedHash` na ordem de toque; achar, acrescentar, tirar e despejar a mais velha custam o mesmo com 200 mil chaves e com dez |
| 76 | **Cabeçalho sem fim no fpHTTP** (uma linha sem CRLF ou milhares de linhas: no fcl-web 3.2 só o prazo de leitura parava) | — | ligado: `TRALfpHttpServer.MaxHeaderSize` (64 KB) e `MaxHeaderCount` (1000 linhas), 431, também no fcl-web 3.2 |
| 77 | **Resposta cortada no caminho tomada por inteira** no [balanceador](balanceador-dedicado) (o servidor de trás termina a resposta fechando a conexão, e um FIN forjado, ou um fim https sem close_notify na OpenSSL 3, parecia o fim) | — | automático: ao cliente HTTP/1.1 a resposta vai em `chunked` e o corte chega como o último pedaço faltando; um fim https sem close_notify é corte |
| 78 | **Difusão do [WebSocket](websocket) presa por um cliente que não lê** (o hub mandava a cada conexão em série, na thread de quem chamou: a chamada, os clientes depois dele e o relógio do keep-alive esperavam o `SendTimeout`) | — | automático: os envios só enfileiram, e threads de escrita esvaziam a fila de cada conexão (o `True` e as contagens de um envio dizem "enfileirado", não "escrito"); ligado: `MaxQueued` (4 MB) em todos os motores, e um envio do hub a um cliente acima dele o fecha com 1008 na hora |

Os itens 3 a 9 respondem com 403, 413 ou 405 **antes** de a sua rota rodar.

## Detalhes que pegam

**CORS.** Desde a `1.2`, `AllowOrigin` vazio recusa toda página de outro site
(antes era `*`, todo mundo). `*` com `AllowCredentials` não funciona: os navegadores
recusam. Vários sites: separe por vírgula.

**Cabeçalhos de segurança.** O que cada opção envia (os valores que a OWASP
recomenda para uma API):

| Opção | Cabeçalho enviado |
|---|---|
| `rshContentTypeOptions` | `X-Content-Type-Options: nosniff` |
| `rshFrameOptions` | `X-Frame-Options: DENY` |
| `rshReferrerPolicy` | `Referrer-Policy: no-referrer` |
| `rshStrictTransport` | `Strict-Transport-Security: max-age=31536000`, só em HTTPS. Atrás de um proxy que faz o HTTPS, quem envia é o proxy |
| `rshContentSecurityPolicy` | `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` |

O último proíbe tudo numa página: use só em servidor que **não** serve HTML (sem
WebModule e sem Swagger). Páginas de um WebModule precisam de uma política própria.

**Força bruta.** Desde a `1.2` só conta senha **conferida e recusada**: pedido
sem login, token vencido e 403 da sua regra não contam. Libere seus próprios IPs
(lista branca) para não se bloquear.

**Indy e fpHTTP** (`2.0 🚧`).

- `SessionTimeout` (30 s por padrão) é quanto uma conexão pode ficar calada - antes
  do pedido, no meio dele ou entre dois pedidos mantidos - no Indy e no fpHTTP; 0 é
  sem prazo. Protege contra cliente que abre conexões e não manda nada (slowloris).
- Indy e fpHTTP nascem com `MaxConnections = 1000` (cada conexão aberta segura uma
  thread); 0 volta a ser sem teto. **Mudança de comportamento** da 2.0.
- O fpHTTP não reserva mais o `Content-Length` declarado: lê o corpo conforme chega,
  e responde 413 sem ler um pedido declarado maior que o teto (o
  `TRALLimitsPlugin.MaxRequestSize`, senão `RALMaxRequestBody`, 1 GB).

**`OnValidateSQL`** (banco pela rede, [DBWare](dbware)). Na 2.0, sem ele o módulo
recusa todo SQL que vem do cliente, a não ser que `AllowAnySQL` esteja ligado; ligado
e sem regra, qualquer cliente logado roda qualquer SQL, inclusive `DELETE`. O evento
também julga a consulta de catálogo que o `gettables` e o `getfields` montam. Exemplo:
só deixar `SELECT`:

```pascal
procedure TForm1.ValidaSQL(ASender: TObject; ARequest: TRALRequest;
  const ASQL: StringRAL; var AAllow: Boolean);
begin
  AAllow := SameText(Copy(Trim(ASQL), 1, 6), 'SELECT');
end;
```

No DAO do FireDAC (`TRALFDConnection`), o `ApplyUpdates` tem o seu próprio:
`OnValidateApplyUpdates` (`1.2`).

**WebModule.** Desde a `1.2`, `DocumentRoot` vazio não serve nada (antes servia a
pasta do executável, com `.ini`, certificados e banco). Aponte para uma pasta só
de arquivos públicos e bloqueie extensões perigosas. Na 2.0, com `Domain` só a pasta dele
é servida, e no Windows os nomes de dispositivo (`CON`, `NUL.tar.gz`, `COM1`...) são
recusados em qualquer trecho do caminho:

```pascal
RALWebModule1.DocumentRoot := 'www';                      // pasta ao lado do .exe
RALWebModule1.BlockedExtensions.Text := 'ini'#13'db'#13'sqlite'#13'pfx'#13'key';
RALWebModule1.FollowLinks := False;                        // não seguir atalhos
```

**Chaves e senhas** (JWT, AES, certificado): fora do código-fonte e do `.dfm`.
Leia de variável de ambiente ou de arquivo protegido ao iniciar.

**AES em tempo constante.** Todo bloco AES do RAL (`TRALCriptoAES` da
[cifra de corpo](criptografia-externa), `RALAESGCM`, o PKCS#12, as cifras do WhatsApp) passa
pela unit `RALAESCore`: AES-NI quando o processador tem e o compilador aceita assembler x86
(Delphi Win32 e Win64, FPC i386 e x86_64, escolhido em execução pelo CPUID) e, nos outros
(Delphi Linux64 e Android, ARM), um AES em Pascal *bitsliced* que não consulta tabela pelos
bytes secretos nem desvia por eles. Um processo que divide a cache da CPU com o seu não
aprende nada medindo tempos. Os dois caminhos dão os bytes do AES padrão em qualquer
plataforma e bitness, os mesmos de OpenSSL, Java, Go ou Python (conferido com os vetores do
FIPS-197, SP 800-38A e SP 800-38D e com a OpenSSL), então o que um lado cifra o outro
decifra. `RALAESAllowHardware := False` força o caminho Pascal (testes). O AES-NI cifra o
CBC a 400-900 MB/s (antes 6-25 MB/s, por tabelas); sem AES-NI o caminho Pascal fica entre
10 e 30 MB/s.

**Swagger**: na 2.0 o `TRALSwaggerModule` passa pela autenticação do servidor como
qualquer rota (`RequireAuth = True` por padrão): o mapa de rotas e o esquema das tabelas
das rotas do `TRALDBCrudModule` só chegam a quem faz login. Um servidor sem plugin de
autenticação não pede nada a ninguém, então ali o documento continua aberto. Para o
documento público da 1.x, `RequireAuth := False` - de preferência só em desenvolvimento.
O mesmo vale para o WSDL do [servidor SOAP](modulo-soap): `WSDLRequireAuth := True`.

**XML** (`2.0 🚧`). O leitor do RAL limita profundidade, atributos e expansão de
entidades, e nunca lê uma entidade externa sem o `OnResolveEntity` - o que
fecha a bomba de entidades e o XXE. Não ligue `OnResolveEntity` para XML que
vem de fora. Ver [XML](xml).

**Atualize o RAL.** O [changelog](roadmap) tem uma seção *Security* com as falhas
corrigidas.

## Veja também
- [Plugins](plugins)
- [Autenticação](autenticacao)
- [Colocar no ar](producao)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `IPListExample`: lista branca e lista negra de endereços ([`Delphi/Console/IPListExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/IPListExample) e [`Lazarus/Console/IPListExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/IPListExample)).
- `BruteForceExample`: bloqueio depois de senhas erradas ([`Delphi/Console/BruteForceExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/BruteForceExample) e [`Lazarus/Console/BruteForceExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/BruteForceExample)).
- `FloodExample`: bloqueio de quem manda pedidos demais ([`Delphi/Console/FloodExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/FloodExample) e [`Lazarus/Console/FloodExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/FloodExample)).
- `RequestLimitsExample`: tamanho máximo do pedido (413) ([`Delphi/Console/RequestLimitsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/RequestLimitsExample) e [`Lazarus/Console/RequestLimitsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/RequestLimitsExample)).
- `SecurityHeadersExample`: cabeçalhos de segurança da resposta ([`Delphi/Console/SecurityHeadersExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/SecurityHeadersExample) e [`Lazarus/Console/SecurityHeadersExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/SecurityHeadersExample)).
- `ConcurrencyExample`: teto de pedidos simultâneos (503) ([`Delphi/Console/ConcurrencyExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ConcurrencyExample) e [`Lazarus/Console/ConcurrencyExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ConcurrencyExample)).
- `CriptoPluginExample`: corpo cifrado entre servidor e cliente (TRALCriptoPlugin) ([`Delphi/VCL/CriptoPluginExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/CriptoPluginExample) e [`Lazarus/LCL/CriptoPluginExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/CriptoPluginExample)).
- `PathTraversalExample`: caminho que sobe de pasta recusado ([`Delphi/Console/PathTraversalExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/PathTraversalExample) e [`Lazarus/Console/PathTraversalExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/PathTraversalExample)).
- `CORSExample`: CORS e o preflight ([`Delphi/Console/CORSExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/CORSExample) e [`Lazarus/Console/CORSExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/CORSExample)).
