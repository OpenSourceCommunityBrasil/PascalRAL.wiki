# Internos: Motores 🚧
[Home](home) > [Guia de contribuição](guia-contribuicao#internos) \> Internos: Motores

Para quem mexe no código: Indy, fpHTTP, CGI, Synopse (mORMot2), Sagui, UniGUI, netHTTP, OkHttp, MsQuic e Kwik. Aqui fica o porquê de cada parte ser como é, e o que
não pode mudar sem quebrar algo. O código traz só a descrição curta de cada coisa.

Conteúdo da versão 2.0, ainda em desenvolvimento (branch `2.0`).

**Regra para todo motor:** um motor cuja biblioteca entrega o caminho já decodificado e
a query à parte chama `TRALRequest.SetDecodedPath`, nunca `Query :=`, que leria um
`%3F` decodificado como começo de query.

## fpHTTP: fcl-web 3.2 e 3.3

O fcl-web serve uma requisição por conexão e, no 3.2, cria uma thread para cada uma.
O RAL põe um pool de threads (`TRALfpHttpWorker`) no lugar: o laço de accept enfileira a
conexão e um trabalhador livre a pega; um trabalhador novo só nasce quando nenhum está
livre, então uma rota que trava não segura a próxima conexão.

**`Active := True` só volta com a porta ouvindo.** O fcl-web abre a porta dentro da
thread do servidor (`Bind`, `Listen` e o laço de accept, que não devolve o controle), e
essa thread só olha o `Active` a cada 50 ms: um cliente que conectava logo depois do
`Active` levava "connection refused" na hora (no loopback o cliente fpHTTP não repete o
SYN). A primeira volta do accept roda com `AcceptIdleTimeout` de 1 ms; a chamada de
ociosidade (ou a primeira conexão perguntada em `OnAllowConnect`) avisa que a porta
ouve e devolve o tempo configurado. `SetActive` espera esse aviso; se a porta não abre
(ocupada), levanta o erro e o servidor fica parado.

O gancho muda de versão para versão do fcl-web, e o código testa o que o fcl-web tem,
não o número do FPC (o trunk é 3.3.1 há anos, com APIs diferentes):

- **fcl-web 3.2**: `CreateConnectionThread` é sobrescrito, enfileira e devolve nil.
- **fcl-web 3.3** (`{$IF DECLARED(TFPHTTPServerConnectionHandler)}`): esse método não
  existe mais; cada conexão vai para um *connection handler* criado por
  `CreateConnectionHandler`. O RAL devolve o seu (`TRALfpHttpConnectionHandler`), que
  entrega a conexão ao mesmo pool. `ConnectionCount` passa a ser a contagem do pool.

O fcl-web 3.3 trouxe limites novos ligados por padrão: no máximo 128 conexões
simultâneas (com um 503 escrito cru no socket, ilegível em TLS), 256 cabeçalhos, linha
de cabeçalho de 32 KB, URL só ASCII e um tempo máximo de 30 s por leitura. O RAL
desliga o teto de conexões, a URL só ASCII e o tempo por leitura: o teto de conexões é o
`MaxConnections` do RAL (vira `MaxLiveConnectionCount`, porque esse fcl-web não chama
mais o `OnAllowConnect`) e o tempo é o `SessionTimeout`. Os limites do cabeçalho ficam,
com os valores do RAL: `MaxHeaderSize` (64 KB) vira o `MaxLineLength` de cada linha e
`MaxHeaderCount` (1000 linhas) o `MaxHeaderCount` do fcl-web. O corpo da requisição, que
no 3.3 fica em `ContentBytes`, é lido sem cópia.

**O cabeçalho no fcl-web 3.2.** O leitor de linha do 3.2 (`ReadString`, privado) não tem
limite: uma linha sem CRLF crescia até o prazo de leitura, e qualquer número de linhas
passava. No 3.2 o `TRALfpHttpConnection.HandleRequest` lê o cabeçalho antes, para o
`FBuffer` do fcl-web (pelo mesmo espelho de campos do corpo), e o entrega inteiro; acima
de `MaxHeaderSize` (o cabeçalho todo, linha do pedido inclusive) ou de `MaxHeaderCount`
linhas, entrega no lugar um pedido de mentira que o `OnCommandProcess` responde com 431
(uma threadvar avisa), e depois lê o que o cliente ainda manda por até 2 s, para o
fechamento não derrubar a resposta. As duas propriedades são publicadas no
`TRALfpHttpServer`, lidas ao ligar; 0 desliga. O caminho do 3.3 não foi compilado (só há
o FPC 3.2.2 na máquina de teste).

**Keep-alive continua desligado** - uma requisição por conexão e `Connection: close`
sempre. O fcl-web 3.3 sabe manter a conexão, mas só de dois jeitos: deixando uma thread
parada em cada conexão ociosa (o que o pool existe para evitar) ou procurando pedidos
pendentes no "tique" do accept ocioso, que exige `AcceptIdleTimeout > 0` - a
configuração que corria com a limpeza do próprio fcl-web no Windows e derrubava o
processo. Ligar também faria o mesmo motor se comportar diferente no 3.2 e no 3.3. Se um
dia vier, que venha opcional e com uma verificação de prontidão do próprio RAL.

## Resposta em fluxo: o que cada motor faz por baixo 🚧

O núcleo só conhece o canal (`TRALResponseStream`: trava, enquadramento chunked,
compressor opcional) e um escritor por motor (`TRALStreamWriter`). Motor sem escritor
fica em memória e manda tudo no fim - correto, só não é ao vivo.

- **Indy e fpHTTP** empurram: o handler escreve direto no socket da conexão, na thread
  do pedido. No Indy, uma resposta HTTP/1.0 não tem chunked: `ContentLength := -2` e a
  conexão fecha no fim. No fpHTTP o "cliente ainda está aí?" é um `select` + `recv` com
  `MSG_PEEK`, que pergunta sem consumir nada.
- **Sagui puxa**: o libmicrohttpd pede bytes quando quer (`sg_httpres_sendstream`).
  Os pedaços vão para uma fila contada por referência, que o callback de leitura
  esvazia e o handler enche; a fila é de quem a soltar por último (o handler ou o
  libmicrohttpd). Uma rota `Streaming` roda numa thread própria e o callback espera só o
  commit, porque o payload do pedido só vale enquanto o callback não retorna (é
  copiado). O fim e o erro são `-1` e `-2` direto: o `sg_eor` do binding devolvia lixo
  no Linux. O libmicrohttpd só nota um cliente que saiu quando uma escrita falha, então
  um fluxo calado e sem SSE (sem ping) não descobre.
- **mORMot2** não tinha como mandar um corpo de tamanho desconhecido: a resposta inteira
  sai depois que o `Request` retorna. O RAL acrescentou ao mORMot2 o
  `BeginChunkedResponse`/`SendChunk`/`EndChunkedResponse` no `THttpServer` (modo
  `smThreads`), genérico, para virar PR no mORMot2. O motor usa sob
  `{$IF DECLARED(THttpServerChunkedState)}`: com um mORMot2 sem a mudança ele compila e
  fica em memória. `smAsync` e `smHttpSys` também ficam em memória até o mORMot2 ganhar o
  equivalente lá.
- **Cliente**: o motor escreve o corpo num "ralo" (`TRALClientStreamSink`) no lugar do
  stream de sempre; no primeiro pedaço o ralo lê status e tipos (`ReadStreamHead`) e
  decide se entrega aos pedaços. O **netHTTP** não deixa: o `THTTPClient` só devolve a
  resposta (e seus cabeçalhos) quando o `Execute` termina, e sem tipo nem codificação
  não dá para separar SSE nem descomprimir - por isso entrega no fim.
- **Compressão em fluxo** usa janela de 4 KB e `memLevel` 5 (uns 30 KB por fluxo, contra
  256 KB do padrão do zlib) e descarrega (`Z_SYNC_FLUSH`) a cada `Send`. O Delphi antes
  do XE2 não tem `deflateInit2`/`inflateInit2`: lá não há compressão nem descompressão aos
  pedaços.

## WebSocket: como cada motor entrega a conexão 🚧

O núcleo só sabe passar a conexão adiante (`src/core/RALUpgrade.pas`); os quadros são do
`TRALWSCodec` (`src/net/RALWebSocket.pas`) e o resto do pacote `RALModuleWebSocketPackage`.

1. A rota responde 101 e põe um `TRALUpgradeHandler` em `TRALResponse.Upgrade`.
2. Depois do `FinishStream`, o motor chama `TakeUpgrade`: o pedido termina ali (o slot do
   `TRALConcurrencyPlugin` volta; uma conexão WebSocket nunca segura slot).
3. O motor escreve `UpgradeHead` direto no socket (a biblioteca não pode escrever nada
   depois), embrulha a conexão num `TRALUpgradeTransport` e:
   - **thread que bloqueia** (Indy, fpHTTP, mORMot2 `smThreads`):
     `TRALBlockingUpgradeTransport.Run` espera leitura, lê sob a trava do transporte (o
     TLS tem um estado só para os dois sentidos) e entrega ao handler (`Feed`);
   - **laço de eventos** (mORMot2 `smAsync`): `OnRead` empurra os bytes com `Feed`, e
     `OnClose` chama `Detached`.
4. No fim, `Release` no handler.

Armadilhas encontradas:

- **fcl-web** escreve a resposta quando o handler volta: o RAL troca a resposta por uma
  `TRALfpHttpResponse` que fica muda depois do 101. Fechar é `shutdown`, nunca `close`: o
  handle é do fcl-web.
- **mORMot2 `smThreads`**: o socket chega ao `OnRequest` por uma threadvar
  (`TRALThreadHttpServer.Process`). O que o mORMot2 já leu junto com os cabeçalhos fica no
  `SockIn`: lê-se com `SockInPending(-1)` e `SockInRead(..., False)`; com
  `UseOnlySockIn = True` ele fica em laço esperando encher o buffer.
- **mORMot2 `smAsync`**: o pipeline roda no `DecodeHeaders` (só para caminhos de rota
  WebSocket, `IsWebSocketPath`), como o WebSocket do próprio mORMot2. O `AfterWrite` tem de
  olhar `fHttp.State = hrsUpgraded`, não o handler: o 101 é escrito antes de o handler ser
  guardado, e o `AfterWrite` herdado fecharia a conexão.
- **http.sys** guarda o socket e tem uma API própria de WebSocket (outra URL, fora do
  pipeline, sem deflate): o `smHttpSys` responde `WebSocketAvailable = False`.

## O heap do FPC e os servidores 🚧

O heap padrão do FPC 3.2 (`rtl/inc/heap.inc`) é por thread. Blocos de até 544 bytes saem
de "OS chunks" de um tamanho só (32 KB, crescendo até 256 KB conforme a thread pede mais);
os maiores, de chunks de 256 KB divididos sob medida. Quando um chunk esvazia, ele vai
para uma lista de reaproveitamento - mas só cabem `MaxKeptOSChunks` (4) nela: do quinto em
diante o chunk volta ao sistema (`munmap`), e o próximo bloco desse tamanho mapeia outro
(`mmap`) e o formata bloco a bloco.

Um pedido do RAL termina com tudo o que alocou liberado. Numa thread que só serve aquela
conexão - o `smThreads` do mORMot2 é uma thread por conexão mantida -, cada classe de
tamanho que só aquele pedido usou esvazia o seu chunk: um `/ping` esvazia 7, e algumas
voltam ao sistema a cada pedido. Por isso o efeito parece vir do pedido: um `Host` com 13
caracteres em vez de 12 move uma string para outra classe e muda quantos chunks são
devolvidos (de ~1 para ~3 `mmap`+`munmap` por pedido), e o servidor cai de ~35 mil para
~12 mil pedidos por segundo, com quase todo o tempo dentro do kernel. O mORMot2 puro não
sofre porque aloca quase nada por pedido; com `cmem` ou com o `fpcx64mm` do mORMot2 o RAL
serve os mesmos ~200 mil em qualquer tamanho de cabeçalho.

`TRALServer.SetActive(True)` sobe `MaxKeptOSChunks` para `RALHeapKeptChunks` (16): os
chunks esvaziados ficam na lista, com os blocos ainda nas listas livres, e o pedido
seguinte os reusa sem chamar o sistema. O custo é a memória que cada thread guarda depois
do pico, no máximo 16 chunks. Não abaixa um valor maior que o programa já tenha posto, só
existe no FPC (`{$IF DECLARED(MaxKeptOSChunks)}`) e não muda nada com outro gerenciador de
memória. O trunk (3.3.1) tem um heap novo (o antigo ficou em `oldheap.inc`, sob `LEGACYHEAP`),
que não lê a constante e devolve as arenas vazias ao heap da própria thread, não ao
sistema; lá o ajuste é inofensivo.

Para medir: `perf` costuma estar bloqueado (`perf_event_paranoid`); `strace -f -c -e
trace=mmap,munmap` sobre o servidor, dividido pelo número de pedidos, mostra o efeito
direto, e um `gdb -batch -ex "thread apply all bt"` repetido (o servidor chamando
`prctl(PR_SET_PTRACER)` quando o `ptrace_scope` é 1) mostra as threads em
`ALLOC_OSCHUNK`/`FPMMAP`/`FPMUNMAP`.

## fpHTTP: o cliente
- Um socket guardado entre pedidos só serve se não houver nada para ler: um socket legível foi fechado pelo outro lado (servidor reiniciou, ociosidade) ou tem bytes que ninguém pediu. A pergunta é feita sem esperar (`SocketIdle`).
- O reenvio do `fphttpclient` num socket mantido que morreu antes da linha de status é defeituoso: o corpo sai de onde o stream parou (o fim) e os cookies já foram entregues ao fio. Por isso `ReadResponse` levanta (`ERALfpConnectionClosed`) e o caso vai para `SendUrl`, que reenvia direito: corpo rebobinado, cookies de novo, e só quando a falha não pode ter sido um pedido que o servidor já processou.
- Certificado: só o callback `OnVerifyCertificate`, nunca `VerifyPeerCert` (que vira `SSL_VERIFY_PEER` sem callback: a OpenSSL aborta numa CA desconhecida antes de o FPC chamar `DoVerifyCert`, e um certificado confiado por pin nunca seria olhado).
- Laço de reconexão única: quando a escrita falha nada foi entregue e reenviar vale para qualquer método (RFC 7230 6.3.1); quando a leitura falha o pedido saiu, e só um método idempotente vai de novo. Um timeout de leitura não é reenviado: só conta como socket velho se o socket foi um que este cliente deixou aberto e a falha voltou rápido demais para ser timeout. O laço mora no motor (não em `BeforeSendUrl`) porque as rotinas de token dos autenticadores chamam `SendUrl` nos próprios laços.
- Os cookies são entregues a cada tentativa: o `fphttpclient` passa a lista ao fio e a esvazia a cada envio.
- `EHTTPClient` com `StatusCode > 0` é uma resposta (vai para `StatusCode`, não para `ErrorCode`); com 0 é `SErrReadingSocket` (o pedido foi escrito).
- `SetTransportError` limpa compressão, cripto e tipo: com o tipo multipart da resposta falha, `ResponseText` tentaria decodificar a mensagem de erro como multipart.
## fpHTTP: o servidor
- O fcl-web cria uma thread por conexão e serve um pedido por conexão: cada pedido pagaria uma thread criada e destruída (e, no FPC, um heap novo). O RAL usa um pool (`TRALfpHttpWorker`): a thread pega as conexões que o laço de accept enfileira, uma por vez, e termina depois de `WorkerIdleTimeout` sem trabalho.
- `MaxConnections`: o fcl-web 3.2 não tem a opção, mas tem a pergunta antes de aceitar (`OnAllowConnect`) e a contagem (`ConnectionCount`); a conexão perguntada ainda não está na contagem, por isso o `<`. O 3.3 tem `MaxLiveConnectionCount`.
- Uma exceção fora de `ProcessCommands` (decodificar o pedido, montar a resposta) responde 500 pelas regras do servidor; o que a resposta já tinha (Content-Encoding, cabeçalho de cifra) não vai sobre o texto de erro.
- A conexão sai da lista antes de ser liberada (e a contagem do servidor com ela): `WaitHandlers` só libera o servidor quando as duas saíram.
- `ConnectionID` é o socket mais a porta do cliente: o sistema reusa o handle de um socket fechado na conexão seguinte.
- `Connection: close` sempre (uma resposta por conexão; RFC 9112 9.6), posto depois de `ProcessCommands` para que um pedido recusado em `ValidateRequest` também o diga.
- O accept fica bloqueante (timeout 0); parar o servidor depende da conexão de despertar feita em `TerminatedSet`. Um timeout ocioso pararia mais rápido, mas corre contra a limpeza das threads de conexão do próprio fcl-web no Windows.
- O destrutor da thread termina e espera antes de qualquer coisa que ela toca ir embora; um servidor liberado logo depois de ativado pode ter a thread a caminho do `accept()`: o que ela abrir é fechado e acordado até ela terminar de fato.
- O certificado em bytes (DER) ganha do nome de arquivo: o fcl-web carrega o certificado a cada conexão, e a memória evita ler arquivo a cada handshake e impede que uma renovação entregue certificado novo com chave velha.
## Indy
- Uma troca que falhou deixa o socket num estado que ninguém conhece, e o `TIdHTTP` o guarda: depois de um timeout de leitura, `Response.KeepAlive` continua verdadeiro, e a resposta que chegou atrasada seria lida como a do próximo pedido. O motor (que sobrevive à chamada, no pool) derruba a conexão; o próximo pedido reconecta.
- Os dois timeouts vêm primeiro no tratamento de erro: o Indy informa os dois como 10060, e só o de leitura quer dizer que o servidor já tem o pedido.
- TLS do servidor: cada conexão aceita recebe o contexto OpenSSL que o handler tem naquele momento, então publicar um contexto novo é a troca inteira; os substituídos vivem até o servidor parar.
- `ParseParams := False`: o RAL lê a query e o formulário por conta própria; decodificar `Params` custava, por pedido, uma busca do charset pelo nome na tabela inteira do Indy (no FPC, convertendo os dois nomes para UTF-16 a cada passo).
- No FPC, a thread de uma conexão que terminou espera a próxima (`TIdSchedulerOfThreadPool`) em vez de ser destruída: um cliente que abre uma conexão por pedido pagaria uma thread (e um heap) por pedido. No Delphi o mesmo pool deixa mais lento (a thread acordada é mais lenta que uma nova), e fica o padrão do Indy.
- Mudar `Port` com o servidor ligado chama o `inherited` antes de reativar: `SetActive` usa `Port`, que só muda quando a classe base grava o novo.
## Synopse (mORMot2)
- Cliente, certificado: o veredito é da cadeia inteira, não da última chamada. A OpenSSL informa o erro no elo onde ele acontece e chama de novo, com ok, para cada elo até a folha; tomar só o último ok deixaria a folha de qualquer cadeia (autoassinada inclusive) confiável.
- `IgnoreCertificateErrors` fica como está: ele vira `SSL_VERIFY_NONE`, e o mORMot nem instala o callback de verificação (o `OnValidateServerCert` nunca seria chamado).
- O contexto TLS é zerado a cada conexão (`InitNetTlsContext`): `TCrtSocket.Open` copia o contexto de volta para quem o passou, com `Enabled`, `CipherName`, `PeerSubject` e `LastError` da conexão anterior.
- Windows: `CASystemStores := [scsCA, scsRoot]` faz a OpenSSL carregar as raízes do sistema; sem isso (a OpenSSL não tem repositório próprio no Windows) todo certificado falharia. Não afrouxa nada: são as mesmas raízes que o SChannel usa. Nos POSIX, `default verify paths` já acha `/etc/ssl/certs`.
- O nome do host: a camada OpenSSL do mORMot só confere o nome quando `HostNamesCsv` é preenchido; o RAL preenche (IPv6 sem colchetes). O SChannel confere sozinho e ignora o campo.
- Um socket mantido que o servidor fechou não é usado: o RAL chama `Request` com `AsRetry=True` (quem decide o reenvio é o RAL), e o mORMot não o reabriria.
- A recusa do certificado sai por `SetTransportError` e `Exit`, não por exceção: um raise ali seria pego pelo `except` do próprio `SendUrl` e reclassificado. Nada do pedido (nem o token) foi enviado ainda.
- A 1.2 compila contra um só mORMot2: a 2.4 stable (commit `2.4.13372`, `SYNOPSE_FRAMEWORK_VERSION`). O `RALSynopseVersion.inc`, incluído pelo servidor e pelo cliente, para o compilador em qualquer outra versão (no Delphi com `{$MESSAGE ERROR}`; o FPC não compara string em `{$IF}`, então ali é uma constante de tamanho -1 com o nome do arquivo na mensagem). O `master` do mORMot2 tirou o `THttpApiServer` do `mormot.net.server` e mudou o tipo do `KeepAlive`, e a stable não tem `hsoHeadersSanitize`: seguir os dois lados custaria um `{$IF}` por diferença, e o dono escolheu a stable. `RAL_MORMOT2_ANY` desliga a checagem para quem quiser portar.
- `KeepAlive` do `THttpClientSocket` é booleano na 2.4 stable (`vHttp.KeepAlive := Parent.KeepAlive`); virou o tempo de keep-alive em ms no `master` (2.4.15007 em diante). O valor passado a `Request` é o tempo em ms, e zero pede `Connection: Close`.
- Servidor, modos: `smThreads` (padrão; uma thread por conexão mantida, até `MaxKeepAliveConnections`, 512), `smAsync` (um laço de eventos, IOCP/epoll/kqueue: conexão ociosa custa socket e buffer, não thread; o pedido ainda roda numa thread de trabalho) e `smHttpSys` (o kernel do Windows; o único modo com HTTP/2). No `smHttpSys` o certificado vem do repositório da máquina (`netsh http add sslcert`), a porta precisa de reserva (`netsh http add urlacl url=https://+:<porta>/ user=<usuário>`) ou de administrador, e `HttpSysDomain` tem de ser o mesmo texto da reserva (`*`, `+` ou `localhost`). Por isso o Object Inspector esconde os arquivos de certificado nesse modo. `aRegisterUri` fica falso: registrar exige administrador, e o erro 5 do `AddUrl` aponta a reserva que falta.
- `MaxConnections` no modo async: o laço recusa acima de `Async.MaxConnections`, então 0 recusaria tudo; o "sem limite" é o número enorme que o próprio construtor do mORMot2 escreve, lido de lá (não copiado). O `smThreads` ignora a propriedade.
- `MaximumAllowedContentLength` não vem de `MaxRequestSize`: o mORMot2 reseta o socket enquanto o cliente envia, e ninguém vê o 413; a checagem do RAL responde 413 depois de ler o corpo.
- A versão do pedido no `smHttpSys` vem da flag `HTTP_REQUEST_FLAG_HTTP2`, não do campo `Version` (que diz 1.1 também para HTTP/2). O id da conexão é o endereço e a porta do outro lado: `ConnectionId` é por stream no HTTP/2, e `RawConnectionId` não serviu num Windows Server; IPv6 com porta não cabe em 64 bits e vira um hash FNV-1a (uma colisão só junta duas conexões numa contagem).
- Um erro fora do tratamento normal vai direto ao mORMot2 (`OutContent`, status), passando por cima da resposta RAL cuja codificação pode ter sido o que levantou.
- `Mode` padrão é `smThreads` porque formulários antigos não gravam `Mode` (valor igual ao padrão): mudar o padrão trocaria o modo deles em silêncio.
## netHTTP
- Transportes compartilhados: o RAL pede um `TRALClient` por dataset, e cada `TNetHTTPClient` próprio seria uma sessão HTTP (uma conexão TCP, um handshake TLS) por dataset. Os clientes apontados para o mesmo lugar com as mesmas configurações dividem o transporte. A chave é a configuração inteira (inclusive o intervalo de PING HTTP/2 e a política de certificado, que são opções de sessão: quem chega primeiro decidiria pelo outro), então tudo é aplicado uma vez na criação, dentro da seção crítica do pool; o `Content-Type` vai no cabeçalho do pedido, porque `FHttp.ContentType` é um cabeçalho customizado do objeto cliente. Contado por referência: o transporte morre quando o último cliente o devolve.
- Uma conexão para todos os pedidos no HTTP/2: o WinHTTP abre uma conexão por pedido simultâneo mesmo com h2 negociado; `WINHTTP_OPTION_MAX_CONNS_PER_SERVER = 1` faz deles streams de uma conexão. A opção é do handle de sessão, que a RTL guarda num campo privado de uma classe da implementation; o RAL chega a ele por RTTI de campo (`TNetHTTPClient.FHttpClient` e `TWinHTTPClient.FWSession`), confere cada passo e desiste em silêncio se os nomes mudarem. O limite entra antes do primeiro pedido quando h2 foi pedido (as threads de um transporte novo abrem os sockets na primeira rajada) e sai assim que uma resposta disser 1.x (no 1.1 uma conexão só enfileira).
- A versão negociada vem do handle do pedido (`WINHTTP_OPTION_HTTP_PROTOCOL_USED`), não de `IHTTPResponse.Version`, que lê a linha de status (o WinHTTP sintetiza "HTTP/1.1" para h2). A impressão digital do certificado (`SSL.Pins`) vem de `WINHTTP_OPTION_SERVER_CERT_CONTEXT` no mesmo handle; os campos do `TCertificate` da RTL não identificam o certificado.
- O PING HTTP/2 é `WINHTTP_OPTION_HTTP2_KEEPALIVE` (164, ausente da RTL): aceito só no handle de sessão, com 4 bytes, a partir de 5000 ms, no Windows 11; o Windows 10 recusa e a sessão fica como estava. Por isso o resultado não é conferido, e a classe responde pela plataforma (quem pergunta é o Object Inspector, sem instância).
- Android: a RTL vai pelo `HttpURLConnection`, que é o OkHttp do AOSP com uma lista de protocolos sem h2; `ProtocolVersion` é aceito e ignorado. `SupportsHTTP2` responde falso ali, e a mensagem aponta o motor OkHttp.
- Os cookies de um redirecionamento são reescritos no pedido antes de a RTL ir para o `Location` (`FollowCookies`), com o destino calculado como a RTL calcula.
- A ordem na resposta: os cabeçalhos entram antes de compressão e cripto serem atribuídas; o contrário entregaria o corpo ainda comprimido (e cifrado).
## Sagui (libsagui / libmicrohttpd)
- `ThreadPerConnection` (padrão verdadeiro): uma thread por conexão, como no Indy. Falso é um pool de `PoolCount` threads em que cada conexão fica na thread que a aceitou: uma rota que bloqueia (banco, outra chamada) faz esperar as outras conexões daquela thread. Numa rota que nunca bloqueia, o modo pool é uns 18% mais rápido.
- O tamanho do pool e o limite de conexões vão antes de escutar: a libmicrohttpd só os lê na configuração do servidor. O limite 0 do RAL ("sem limite") vira um número enorme, porque a libmicrohttpd lê 0 como "não aceita nada".
- Os limites de corpo (4 MB) e de upload (64 MB) da libsagui são abertos (metade do intervalo, para nenhuma soma estourar): passados eles, a biblioteca derruba a conexão sem 413. O limite do RAL é `TRALLimitsPlugin.MaxRequestSize`.
- O corpo do pedido é uma vista só-leitura do buffer da biblioteca, que vive até o callback voltar (mais que o pedido). O tamanho declarado vai antes de `ValidateRequest`; formulário e multipart a libmicrohttpd já separa em campos e arquivos.
- Resposta sem corpo é um fim normal de stream (`sg_eor(False)`); o fim de erro sairia como chunked sem terminador e o WinHTTP recusaria a resposta inteira.
- Um pedido que falhou antes de a resposta ser enfileirada recebe 500, com cabeçalhos e cookies limpos; o stream que não chegou à libsagui é liberado ali.
## MsQuic: o cliente
- Não é HTTP: o que viaja é o quadro binário do RAL (método, URL, pares de cabeçalho, corpo, cada um com tamanho na frente), um stream QUIC por pedido. Por isso `SupportsHTTP2` é falso.
- `ShareConnection` importa mais aqui que em qualquer motor: streams QUIC são independentes, e N threads numa conexão é multiplexação (um handshake, um controle de congestionamento, um pacote perdido atrasa só o pedido dele). O pool é dono da conexão; o motor só devolve a referência de quem divide (fechar quando o último sai faria cada pedido pagar um handshake). A conexão é aberta dentro da trava, para quem chega depois encontrar o handshake pronto.
- Um registration por processo: é o contêiner das threads de trabalho do MsQuic, dimensionadas pela máquina; um por conexão daria um pool de threads por conexão. As configurações ficam em cache ao lado, pela ALPN, pela forma de julgar o certificado e pelos dois timeouts.
- `IdleTimeoutMs` é o número próprio (`RALQUICIDLETIMEOUT`), o mesmo do servidor, não o `ConnectTimeout` (o QUIC negocia o menor dos dois lados). `MaxAckDelayMs` fica no padrão do protocolo (25 ms): com uma só thread de despacho no servidor as respostas saem em série e o ACK vai junto da próxima; forçar 1 ms não mudava a CPU e custava um ACK por milissegundo em cada conexão ociosa (bateria, no celular).
- Quem valida o certificado: no Windows, o sistema; nos outros, a verificação de plataforma do msquic é um stub (sem DEFER recusa tudo; com DEFER responde SUCCESS para qualquer um), então quem valida é a OpenSSL (cadeia e nome contra o arquivo de CAs). No Android as CAs ficam um arquivo por certificado com o hash antigo do assunto, que a OpenSSL 3 não acha: o repositório é copiado num PEM só, uma vez por processo (o do módulo Conscrypt ganha, no Android 14). Sem CAs, a validação falha fechada (um pin ainda decide pelo próprio host).
## MsQuic: o servidor
- Não é HTTP/3 (o MsQuic só faz o transporte: streams, TLS 1.3, ALPN; sem o enquadramento da RFC 9114 nem QPACK): as duas pontas têm de ser RAL. O ganho é o transporte: cada pedido é um stream QUIC independente, e um pacote perdido atrasa só o pedido dele (no TCP, HTTP/2 inclusive, atrasa todos); a conexão sobrevive à troca de rede do cliente.
- O formato no fio: um pedido por stream bidirecional; o stream delimita a mensagem (o outro lado fecha o envio quando o pedido acaba; o servidor fecha o seu quando a resposta acaba). Pedido: `uint8` método (ordinal de `TRALMethod`), `uint32` + URL, `uint32` contagem e por cabeçalho `uint32` + nome e `uint32` + valor, `uint32` + corpo. Resposta: `uint16` status, `uint32` + content type, `uint32` contagem + pares, `uint32` + corpo. Little endian. Um quadro que não cabe no que chegou é 400: um tamanho lido da rede é um pedido de alocação de um estranho. Um byte de método além do último real vira `amUNKNOWN` (501).
- Threads: todo callback roda numa thread de trabalho do MsQuic, criada dentro da biblioteca C. `IsMultiThread` vai antes do listener (o `BeginThread` nunca roda para elas, e o gerenciador de memória não travaria); nenhuma exceção volta para o C (cada callback termina num `except` que vira status QUIC). A rota não roda nessas threads: o pedido entra numa fila e o pool de despacho (`PoolCount`) responde. O MsQuic liga uma conexão a uma thread: uma rota rodando ali pararia todos os streams da conexão.
- `PoolCount` padrão 1: para rota que só calcula, uma segunda thread não paga (medido em três formatos de cliente: igual ou pior, e um terço a menos no pipeline); para rota que espera (DBWare, DAO) uma thread vira a fila do servidor inteiro, e o número deve seguir o pool do banco.
- A fila: o despertar (chamada ao kernel) só acontece quando há quem esperar; o trabalhador pega tudo o que cabe numa só tomada da trava, mas nunca mais de um item enquanto outro trabalhador estiver parado; a fila é consultada antes do evento (só a fila vazia estaciona).
- `MaxRequestSize` é aplicado enquanto os bytes chegam, antes de guardá-los; o resto é drenado e a resposta é o mesmo 413.
- O corpo da resposta vem primeiro (`TakeWireStream` decide entre corpo cru e multipart e reescreve `ContentType`, `ContentDisposition`, `ContentEncoding`); só os cabeçalhos com valor vão no quadro.
- Pacing desligado: espalhar uma rajada é bom para transferência grande e só acrescenta latência a respostas pequenas.
- Uma chave cifrada usa a credencial protegida (com a senha).
- O pool para enquanto o registration ainda vive: responder (`StreamSend`) e devolver um stream da fila (`StreamClose`) são feitos pelas threads do registration, e `RegistrationClose` só espera as conexões.
- Tudo o que pode falhar ao ligar fica dentro do `try`: a base já escreveu `Active := True`, e um servidor ativo sem escutar não liga de novo.
- O número de streams vai num parâmetro de transporte de 16 bits: acima disso seria truncado.
## Kwik e OkHttp (Android)
- Kwik fala o mesmo fio do MsQuic (o quadro de `RALQuicFrame` num stream próprio): um celular com Kwik e um desktop com MsQuic falam com o mesmo `TRALMsQuicServer`. Existe porque o MsQuic no Android pede uma `libmsquic.so` feita com o NDK (ninguém publica; a plataforma não é suportada pelo projeto) e porque toda pilha oficial do Android (OkHttp, Cronet, HttpEngine) é cliente HTTP, sem stream cru. O Kwik é QUIC em Java puro (quatro jars, sem código nativo). Custo: LGPL v3 (ver o README da unidade antes de embarcar num aplicativo fechado); TLS 1.3 do agent15, que quer ECDHE secp256r1 e `java.time`: piso Android 8.0 (API 26).
- OkHttp existe para o único caso que o netHTTP não cobre: HTTP/2 no Android (o `HttpURLConnection` da plataforma não oferece h2 na ALPN). Nas outras plataformas a classe existe e se registra (o IDE lista os motores registrados), mas recusa o pedido. Precisa dos jars do okhttp e da ponte; okio e kotlin-stdlib já vêm no runtime Android do RAD Studio.
- As pontes JNI (`RalKwik`, `RalOkHttp`) são planas de propósito: métodos estáticos, argumentos primitivos e um resultado por thread, porque cada objeto que cruza a JNI custa uma ligação.
- Compartilhamento: uma conexão TLS é julgada uma vez, no handshake, e quem reusa herda o veredito de quem abriu; por isso a política de certificado entra na chave (só clientes que julgam igual dividem), com o destino e o keep-alive (só quem abre a conexão o define). No OkHttp o pool é do próprio OkHttp, um cliente por combinação de configurações.
- O "juiz" Java só vai junto quando a aplicação decide (pin, `OnValidateServerCert` ou `svNever`): a presença dele diz à checagem de nome da ponte que o nome não importa. Sem juiz, a ponte é o OkHttp puro (a plataforma julga a cadeia e o `OkHostnameVerifier` o nome).
- `Set-Cookie`: só o par nome=valor vai para o jar; `AddCookies` separa por `;` e transformaria `Path=/` e `HttpOnly` em cookies.
- As funções `Supports*` ficam fora do `{$IFDEF}`: quem pergunta é o Object Inspector, no Windows, para um projeto Android.
## UniGUI
- `ClientInfo.ConnectionID` fica 0: o servidor é do UniGUI, o RAL só engancha os eventos e não recebe o contexto dono do socket.
## CGI (FPC)
- O CGI do FPC preenche `ClientInfo.IP` (de `REMOTE_ADDR`), a porta e o User-Agent, como os outros motores: as listas de IP e o rate limit passam a enxergar o cliente.
## NgHttp2: o binding e a divisão de threads
- `src/bindings/nghttp2.pas` foi traduzido do `nghttp2.h` da 1.59 (a mais velha aceita: `NGHTTP2Load` recusa uma biblioteca anterior) e conferido contra a 1.68. A API é estável desde a 1.0, e os registros só crescem no fim. Cobre as sessões alimentadas por `nghttp2_session_mem_recv`/`mem_send`, as callbacks, HEADERS, DATA com data provider (adiado e NO_COPY), trailers, SETTINGS, RST, GOAWAY, PING, o codificador HPACK (para os vetores da RFC 7541) e as opções contra as inundações conhecidas, que quem chama testa antes de usar (são `nil` numa biblioteca que não as exporta).
- Uma thread de poll é dona de cada conexão e da sua sessão nghttp2. Os pedidos rodam num pool de workers e devolvem a resposta por uma fila travada (`TRALNgHttp2Link`), então só a dona toca a sessão. Um worker que termina depois de a conexão fechar encontra a conexão do link `nil` e descarta a resposta. Os streams são contados por referência: a conexão segura o stream enquanto ele está aberto, o worker enquanto o pedido roda.
## RALSocket: a fila do listen
- `RALSocketListenBacklog` é 4096 (o sistema limita ao máximo dele). Com uma fila curta, uma rajada de conexões (clientes voltando depois de um restart) perde SYNs, e cada SYN perdido custa ao cliente um segundo ou mais até a nova tentativa. Vale para todo servidor sobre `RALSocket`: broker MQTT, SMTP/POP3/IMAP, balanceador, FastCGI, SCGI, uwsgi e NgHttp2.
