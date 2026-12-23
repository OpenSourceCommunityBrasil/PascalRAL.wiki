[Home](home) \> Paleta de componentes
# Paleta de componentes

Na IDE (Delphi e Lazarus) os componentes do RAL ficam em abas. A aba diz o que o componente é, pela regra abaixo.

**Ordem em cada requisição:** os plugins de servidor rodam antes dos módulos; se um plugin devolve falso, nenhuma rota é acionada.

## RAL - Server

Só servidores: o componente tem socket e/ou escuta em uma porta. Servidores sem motor padrão (CGI, InProc, WebBroker, UniGUI) têm um tipo próprio e ficam aqui também. Ícone: Server Base, com a parte branca na cor do motor.

`TRALAdvancedHTTPServer`, `TRALBalancer`, `TRALCGIServer`, `TRALFastCGIServer`, `TRALIMAPServer`, `TRALInProcServer`, `TRALIndyServer`, `TRALMQTTBroker`, `TRALMQTTSNGateway`, `TRALMsQuicServer`, `TRALNgHttp2Server`, `TRALPOP3Server`, `TRALSCGIServer`, `TRALSMTPServer`, `TRALSaguiServer`, `TRALSynopseServer`, `TRALUniGUIServer`, `TRALUwsgiServer`, `TRALWebBrokerServer`, `TRALWebModuleServer` (Lazarus), `TRALXSocketServer`, `TRALfpHttpServer`

## RAL - Server Plugins

Plugins de servidor: dependem de um servidor (propriedade `Server`) e têm **prioridade**; o servidor os executa a cada requisição, na ordem das prioridades, antes dos módulos. Se um plugin recusa a requisição, nenhuma rota é acionada. Ícone: Server Plugin Base.

`TRALAuthorizationPlugin`, `TRALBlackListPlugin`, `TRALBruteForcePlugin`, `TRALCORSPlugin`, `TRALCSRFPlugin`, `TRALCompressPlugin`, `TRALConcurrencyPlugin`, `TRALCriptoPlugin`, `TRALFeatureFlags`, `TRALFloodPlugin`, `TRALForwardedPlugin`, `TRALHealthPlugin`, `TRALHttpsRedirectPlugin`, `TRALHypermediaPlugin`, `TRALJSONBodyPlugin`, `TRALJobQueue`, `TRALLimitsPlugin`, `TRALLogPlugin`, `TRALMaintenancePlugin`, `TRALMethodOverridePlugin`, `TRALMetricsPlugin`, `TRALOIDCLogin`, `TRALPathTraversalPlugin`, `TRALRateLimitPlugin`, `TRALResponseCachePlugin`, `TRALSSLPlugin`, `TRALScheduler`, `TRALSecurityHeadersPlugin`, `TRALSelfSignedPlugin`, `TRALServerBasicAuth`, `TRALServerDigest`, `TRALServerJWTAuth`, `TRALServerOAuth2`, `TRALServerWSSecurityAuth`, `TRALTracePlugin`, `TRALUploadScanPlugin`, `TRALWhiteListPlugin`

## RAL - Client

Clientes que consomem um servidor ou serviço por conta própria e **não dependem de um `TRALClient`**: o próprio `TRALClient` e os clientes de protocolo (SMTP, IMAP, POP3, MQTT, Redis, WebSocket, DNS). Ícone: Client Base; nos clientes de protocolo a elipse branca vira o símbolo do protocolo.

`TRALClient`, `TRALDNSResolver`, `TRALHubClient`, `TRALIMAPClient`, `TRALMQTTClient`, `TRALMQTTSNClient`, `TRALPOP3Client`, `TRALRedisClient`, `TRALSMTPClient`, `TRALSOAPClient`, `TRALWebSocketClient`

## RAL - Client Plugins

Dependem de um cliente (um `TRALClient` ou um cliente de protocolo) e adicionam recursos a ele: autenticação do cliente, TLS do cliente, canais de chat, clientes gRPC, JSON-RPC e MCP, componentes de banco ligados ao cliente. Ícone: Client Plugin Base.

`TRALChatDiscord`, `TRALChatGateway`, `TRALChatMeta`, `TRALChatSlack`, `TRALChatTeams`, `TRALChatTelegram`, `TRALChatWhatsApp`, `TRALChatWhatsAppWeb`, `TRALClientBasicAuth`, `TRALClientDigest`, `TRALClientJWTAuth`, `TRALClientOAuth2`, `TRALClientOIDCAuth`, `TRALDBBufDataset`, `TRALDBConnection`, `TRALDBFDMemTable`, `TRALDBZMemTable`, `TRALDKIMSigner`, `TRALEventBusMQTT`, `TRALGrpcClient`, `TRALHubMQTTBackplane`, `TRALHubRedisBackplane`, `TRALJSONBindSourceAdapter`, `TRALJSONRPCClient`, `TRALMCPClient`, `TRALMQTTBasicAuth`, `TRALMQTTCustomAuth`, `TRALMQTTDataSetLink`, `TRALMQTTNetTokenAuth`, `TRALMQTTSASAuth`, `TRALMQTTSCRAMAuth`, `TRALMQTTSelfTokenAuth`, `TRALMailQueue`, `TRALOAuth2Loopback`, `TRALRedisSubscriber`, `TRALSSLClientPlugin`

## RAL - Modules

Módulos: só quem **registra rotas** no servidor (`Server`). Um componente que não registra rota não é módulo. Módulos não têm prioridade. Ícone: Module Base.

`TRALACMEModule`, `TRALChatWebhookModule`, `TRALControllerModule`, `TRALDBCrudModule`, `TRALDBModule`, `TRALGraphQLModule`, `TRALGrpcModule`, `TRALHubModule`, `TRALJSONRPCModule`, `TRALMCPModule`, `TRALMQTTRestModule`, `TRALMailRestModule`, `TRALProxyModule`, `TRALSOAPModule`, `TRALSignalRModule`, `TRALStatefulModule`, `TRALSwaggerModule`, `TRALViewModule`, `TRALWebModule`, `TRALWebSocketModule`

## RAL - Storage

Formatos de transporte: registram um storage e leem o fluxo do contexto para um tipo próprio (JSON, BSON, CSV, BIN, XML). Ícone: Storage Base, com o texto do formato.

`TRALStorageBINLink`, `TRALStorageBSONLink`, `TRALStorageCSVLink`, `TRALStorageJSONLink`, `TRALStorageXMLLink`

## RAL - Standalone

Componentes independentes: não dependem de ninguém, não registram rota e não são servidor, cliente, plugin nem storage (hospedagem, senhas, bot de chat, armazéns chave/valor, ajudantes de e-mail...). Ícone: Standalone Base.

`TRALChatBot`, `TRALChatDBStore`, `TRALChatFlow`, `TRALChatStore`, `TRALClamAVScanner`, `TRALConfig`, `TRALDKIMVerifier`, `TRALEventBus`, `TRALFileStore`, `TRALGraphQLDBBinding`, `TRALJobDBStore`, `TRALMCPDBTools`, `TRALMCPServer`, `TRALMCPStdio`, `TRALMailStore`, `TRALMailVerifier`, `TRALMemoryStore`, `TRALMustacheEngine`, `TRALObjectSettings`, `TRALOpenPGP`, `TRALPasswordHasher`, `TRALPasswordList`, `TRALRedisSentinel`, `TRALRedisStore`, `TRALSMIME`, `TRALServiceContainer`, `TRALServiceHost`, `TRALSystemLog`, `TRALTask`, `TRALUpstream`

## RAL - DAO

Complemento de terceiros (FireDAC) para ajudar a migrar do RESTDW para o RAL. Ícones próprios.

`TRALFDConnection`, `TRALFDQuery`

## Como decidir onde um componente novo entra

1. Escuta em uma porta ou tem socket: **Server**.
2. Depende de um servidor e tem prioridade: **Server Plugins**.
3. Registra rota: **Modules**.
4. Depende de um cliente e adiciona recurso: **Client Plugins**.
5. Consome um servidor ou serviço sozinho: **Client**.
6. Registra um storage e lê o fluxo do contexto: **Storage**.
7. Nada disso: **Standalone**.
