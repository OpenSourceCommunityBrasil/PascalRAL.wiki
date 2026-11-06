# Internos: Motores 🚧
[Home](home) > [Guia de contribuição](guia-contribuicao#internos) \> Internos: Motores

Para quem mexe no código: Indy, fpHTTP, CGI, Synopse (mORMot2), Sagui, UniGUI, netHTTP, OkHttp, MsQuic e Kwik. Aqui fica o porquê de cada parte ser como é, e o que
não pode mudar sem quebrar algo. O código traz só a descrição curta de cada coisa.

Conteúdo da versão 2.0, ainda em desenvolvimento (branch `2.0`).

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
desliga todos, para que o 3.3 sirva o que o 3.2 servia: o teto de conexões é o
`MaxConnections` do RAL (vira `MaxLiveConnectionCount`, porque esse fcl-web não chama
mais o `OnAllowConnect`) e os limites de tamanho são os dos plugins. O corpo da
requisição, que no 3.3 fica em `ContentBytes`, é lido sem cópia.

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
