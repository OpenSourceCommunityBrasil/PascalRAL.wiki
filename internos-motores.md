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
