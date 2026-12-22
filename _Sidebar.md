**Começar**
- [O que é o PascalRAL](o-que-e)
- [Instalação](instalacao)
  - [Pelo DPM](instalacao-dpm) 🚧
- [Primeiro servidor e cliente](quick-examples)
- [Paleta de componentes](paleta)
- [Atualizar de versão](atualizacao)
- [Migrar para a 2.0](migrar-para-2.0) 🚧
- [Migrador de projetos](migrador) 🚧
  - [Migrar do REST DataWare](migrar-do-rdw) 🚧

**Servidor**
- [Rotas e parâmetros](rotas)
- [Rotas avançadas: tipos, grupos, versões](rotas-avancadas) 🚧
- [Ler o pedido e responder](pedido-resposta)
- [Objetos no corpo](objetos) 🚧
  - [Validação](validacao) 🚧
  - [Controllers por atributos](controllers) 🚧
- [Resposta em fluxo](resposta-em-fluxo) 🚧
- [Plugins](plugins) 🚧
  - [Log, erros, limites, saúde](operacao) 🚧
  - [Feature flags](feature-flags) 🚧
  - [HAL, JSON:API e HTML](hipermidia) 🚧
- [Serviços (contêiner de dependências)](servicos) 🚧
- [Barramento de eventos](eventos) 🚧
- [Tarefas em segundo plano](tarefas) 🚧
- [Recursos com estado](recursos-com-estado) 🚧
- [Redis e Valkey](redis) 🚧
  - [Alta disponibilidade com Sentinel](redis-sentinel) 🚧
- [Autenticação](autenticacao)
  - [Papéis e políticas](autorizacao) 🚧
  - [OpenID Connect (Google, Microsoft, Keycloak)](oidc) 🚧
  - [Senhas, revogação e TOTP](senhas) 🚧
- [Banco de dados (DBWare)](dbware)
  - [Stored procedures](stored-procedures) 🚧
  - [Recursos REST sobre tabelas (data API)](dbware-recursos) 🚧
- [Servir site e arquivos](web-module)
  - [Templates (Mustache)](templates) 🚧
  - [Páginas e HTMX](paginas) 🚧
  - [Sessões](sessoes) 🚧
  - [Proteção CSRF](csrf) 🚧
  - [Antivírus em uploads](uploads-antivirus) 🚧
- [JSON-RPC 2.0](jsonrpc) 🚧
- [GraphQL](graphql) 🚧
- [Servidor MCP (IA)](mcp) 🚧
- [Protocol Buffers](protobuf) 🚧
  - [gRPC](grpc) 🚧
- [WebSocket](websocket) 🚧
- [Hubs (WebSocket)](hubs) 🚧
- [SignalR](signalr) 🚧
- [Swagger e Postman](swagger)
- [Servidor SOAP](modulo-soap) 🚧
- [WS-Security](ws-security) 🚧
- [HTTPS](https)
- [Criptografia ponto a ponto](criptografia-externa)
  - [Curvas, HKDF e AES-GCM](criptografia-curvas) 🚧
- [Segurança para produção](seguranca)
- [Colocar no ar](producao)
  - [Atrás de um proxy](atras-de-proxy) 🚧
  - [Balanceador e proxy reverso](balanceador) 🚧
  - [Balanceador dedicado](balanceador-dedicado) 🚧
  - [RALProxy](ralproxy) 🚧
  - [Serviço e daemon](servico) 🚧
  - [Configuração externa](configuracao) 🚧
  - [Agendador](agendador) 🚧
  - [Fila de jobs](fila-de-jobs) 🚧
  - [FastCGI](fastcgi) 🚧
  - [SCGI e uwsgi](scgi-uwsgi) 🚧
  - [IIS e Apache](iis-apache) 🚧
- [Desempenho](desempenho)
- [Testes em memória](testes-em-memoria) 🚧

**MQTT** 🚧
- [O que é e quando usar](mqtt) 🚧
- [Cliente MQTT](cliente-mqtt) 🚧
- [Broker MQTT](broker-mqtt) 🚧
- [MQTT-SN](mqtt-sn) 🚧
- [Ponte REST](mqtt-rest) 🚧
- [Segurança](mqtt-seguranca) 🚧
- [Rede ruim](mqtt-confiabilidade) 🚧

**E-mail** 🚧
- [Mensagens](email) 🚧
- [Enviar](email-envio) 🚧
- [Enviar por REST e ação](email-rest) 🚧
- [Receber](email-servidor) 🚧
- [Ler a caixa postal](email-caixa) 🚧
- [Verificar o que chega](email-verificacao) 🚧
- [Servir caixas postais](email-caixas-servidor) 🚧
- [S/MIME](email-smime) 🚧
- [OpenPGP](email-openpgp) 🚧

**Chatbot** 🚧
- [O robô e os canais](chatbot) 🚧
- [Telegram](chatbot-telegram) 🚧
- [WhatsApp oficial, Messenger e Instagram](chatbot-whatsapp) 🚧
- [WhatsApp Web (sem API oficial)](chatbot-whatsapp-web) 🚧
- [Gateways REST (WhatsApp não oficial)](chatbot-gateway) 🚧
- [Discord](chatbot-discord) 🚧
- [Slack](chatbot-slack) 🚧
- [Microsoft Teams](chatbot-teams) 🚧
- [Conversa em etapas](chatbot-fluxo) 🚧

**Cliente**
- [O cliente](cliente)
- [HTTP/2](http2)
- [HTTPS no cliente](https-cliente-ral)
- [Cliente SOAP](cliente-soap) 🚧
- [LiveBindings (Delphi)](livebindings) 🚧
- [Android](android)

**Motores**
- [Qual motor escolher?](qual-motor)
- [Compatibilidade](compatibilidade)
- [Recursos](recursos)
- [QUIC](quic)
- [Motor NgHttp2 (HTTP/2)](motor-nghttp2) 🚧
- [Motor XSocket](motor-xsocket) 🚧
- [Motor AdvancedHTTP (experimental)](motor-advancedhttp) 🚧

**Avançado**
- [XML](xml) 🚧
- [Storage XML](storage-xml) 🚧
- [Criar um módulo](criar-modulo) 🚧
- [Criar um plugin](criar-plugin) 🚧
- [Corpo sem cópias](corpo-unico) 🚧

**Ajuda**
- [Problemas comuns](problemas-comuns)
- [Atualizar o Indy](atualizar_indy)
- [Várias versões do Delphi](multiplas-versoes)
- [Vídeos e guias](guias-externos)
- [Módulos de terceiros](lista-plugins)
- [Licenças](licencas)
- [Contribuir](guia-contribuicao)
- [Roadmap e changelog](roadmap)

🚧 = em desenvolvimento, pode mudar
