# Recursos
[Home](home) \> Recursos

O que a Pascal Rapid API Library (RAL) faz, e desde qual versão. Até a 1.2 era só HTTP e
REST; a 2.0 acrescenta [WebSocket](websocket) e [SignalR](signalr), [gRPC](grpc),
[GraphQL](graphql), [SOAP](modulo-soap), [JSON-RPC](jsonrpc) e [MCP](mcp), [MQTT](mqtt),
[e-mail](email), [chatbots](chatbot) e [proxy reverso e balanceador](balanceador).

Legenda: ✔ tem · ❔ não testado · 📅 planejado · `2.0 🚧` = em
desenvolvimento, ainda não lançado e **pode mudar**.

## Servidor

| Recurso | Desde | Detalhe |
|---|---|---|
| Métodos HTTP | 1.0 | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, TRACE; método desconhecido responde 501 (`1.2`) |
| HTTP/1.1 | 1.0 | todos os motores |
| HTTP/2 | `1.2` | servidor mORMot2 no modo `smHttpSys` (Windows); ver [HTTP/2](http2) |
| QUIC | `1.2` | MsQuic e Kwik, só RAL com RAL (não é HTTP/3); ver [QUIC](quic) |
| HTTP/3 | 📅 | planejado |
| Compressão | 1.0 | deflate, zlib, gzip; brotli e zstd com pacote à parte |
| Não comprimir o que já vem comprimido (imagem, zip, pdf...) | `1.2` | |
| CORS | 1.0 | fechado por padrão a partir da `1.2` |
| IPv4 / IPv6 | 1.0 | conforme o motor |
| Tipos MIME | 1.0 | lista da IANA + a do sistema; `AddMIMEType` para os seus |
| Portas | 1.0 | 0 a 65535 |
| Servir site e arquivos ([WebModule](web-module)) | 1.0 | cache HTTP, faixas de bytes, página índice: `1.2` |
| Páginas HTML com [templates Mustache](templates) (`TRALMustacheEngine`) | `2.0 🚧` | |
| [Páginas com visões e HTMX](paginas) (`TRALViewModule`, `TRALHtmx`), [sessões](sessoes) em memória, armazém ou cookie, [proteção CSRF](csrf), sanitizador de HTML e leitura de User-Agent | `2.0 🚧` | |
| [Antivírus em uploads](uploads-antivirus) (ClamAV) | `2.0 🚧` | |
| Cliente [Redis e Valkey](redis) (RESP2/RESP3, pool, pub/sub, TLS) e sessões, limites e hubs compartilhados por vários servidores pelo Redis | `2.0 🚧` | |
| [Redis Sentinel](redis-sentinel): o cliente acha o master sozinho, atravessa o failover e lê das réplicas | `2.0 🚧` | |
| Chamadas de procedimento em [JSON-RPC 2.0](jsonrpc) (servidor, cliente, lotes, objeto por RTTI) | `2.0 🚧` | |
| [WebSocket](websocket) nas rotas (Indy, fpHTTP, mORMot2), cliente com `wss://`, proxy e reconexão, `permessage-deflate`, grupos; [hubs](hubs) com `ralhub.js` e backplane MQTT | `2.0 🚧` | |
| Servidor [MCP](mcp) para assistentes de IA (ferramentas, recursos, prompts; stdio e HTTP; cliente) | `2.0 🚧` | só a revisão `2026-07-28` |
| [X25519, Ed25519, HKDF e AES-GCM](criptografia-curvas) em Pascal puro | `2.0 🚧` | |
| Banco de dados pela rede ([DBWare](dbware)) | 1.0 | pool de conexões: 1.1 |
| Documentação Swagger (OpenAPI 3.0) e exportação Postman | 1.0 | ver [Swagger](swagger) |
| [Plugins](plugins) (cada recurso é um componente que se liga ao servidor) | `2.0 🚧` | |
| [Módulos de terceiros](criar-modulo) com pedido e resposta próprios | `2.0 🚧` | |
| Corpo do pedido e da resposta sem cópias; corpos grandes em disco | `2.0 🚧` | ver [Corpo sem cópias](corpo-unico) |
| Limite de requisições processadas ao mesmo tempo | `2.0 🚧` | ver [Desempenho](desempenho) |
| Serviço SOAP 1.1 e 1.2 com WSDL gerado | `2.0 🚧` | ver [Servidor SOAP](modulo-soap) |
| Broker MQTT 3.1.1 e 5.0, gateway MQTT-SN, ponte REST | `2.0 🚧` | ver [Broker MQTT](broker-mqtt) |

## Segurança

| Recurso | Desde | Detalhe |
|---|---|---|
| HTTPS (TLS 1.2 e 2.0) | 1.0 | conforme o motor; ver [HTTPS](https) |
| Certificado autoassinado gerado e renovado pelo RAL | `2.0 🚧` | ver [Certificado automático](certificado-automatico) |
| Lista de IPs liberados e bloqueados | 1.0 | |
| Proteção contra força bruta (senha errada repetida) | 1.0 | conta só senha recusada a partir da `1.2` |
| Limite de pedidos por IP (flood) | 1.0 | |
| Bloqueio de `../` no caminho (path traversal) | 1.0 | |
| Tamanho máximo do pedido | 1.1 | |
| Validar o SQL que chega pela rede (`OnValidateSQL`) | 1.1 | |
| Cabeçalhos de segurança (nosniff, HSTS, CSP...) | `1.2` | |
| Esconder o texto da exceção num erro 500 | `1.2` | |
| Criptografia ponto a ponto (AES) | 1.0 | CBC com verificação de integridade: 1.1; chave com PBKDF2: `1.2`; ver [Criptografia](criptografia-externa) |
| Cliente aceita só o certificado esperado (pin) | 1.1 | ver [HTTPS no cliente](https-cliente-ral) |

Checklist para produção: [Segurança](seguranca).

## Autenticação

| Tipo | Desde | Padrão |
|---|---|---|
| Basic | 1.0 | RFC 7617 |
| JWT (HS256/384/512) | 1.0 | RFC 7519; token em cookie: 1.1; RS256/ES256: `2.0 🚧` |
| Digest | `2.0 🚧` | RFC 7616 (MD5, SHA-256, SHA-512-256) |
| OAuth2 | `2.0 🚧` | RFC 6749/6750, PKCE, introspecção, JWKS |
| OAuth 1.0a | — | removido na `2.0 🚧` (nunca funcionou) |

Ver [Autenticação](autenticacao).

## Criptografia e codificação

| Recurso | Detalhe |
|---|---|
| AES | 128, 192 e 256 bits, CBC, PKCS#7 |
| Hash | MD5, SHA-1, SHA-2 (224, 256, 384, 512, 512/224, 512/256), HMAC |
| Derivação de chave | PBKDF2-HMAC-SHA256 (`1.2`) |
| Codificação | Base64, Base64url, URL, HTML, hexadecimal |

## Tipos de aplicação servidora

| Tipo | |
|---|---|
| Aplicação com janela (VCL, FMX, LCL) | ✔ |
| Aplicação console | ✔ |
| Daemon Linux (console) | ✔ |
| CGI (atrás do IIS, Apache, nginx) | ✔ |
| ISAPI | ❔ |

Ver [Colocar no ar](producao).

## Rotas

| Recurso | Desde |
|---|---|
| Subníveis ilimitados (`/api/v1/clientes`) | 1.0 |
| Parâmetro no caminho (`/clientes/:id`) | 1.0 |
| Métodos permitidos e autenticação por método | 1.0 |
| Um procedimento por verbo na mesma rota | 1.1 |
| Atalhos `Allow([...])` e `SkipAuth([...])` | `1.2` |
| Verbo não permitido responde 405 com `Allow` | `1.2` |
| Parâmetros de entrada e saída declarados (`InputParams`, `OutputParams`) | `1.2` (saída) |
| Parâmetro tipado e com restrições (`:id<int:range(1,99)>`, regex) | `2.0 🚧` |
| Parâmetro opcional (`:status?`) e curinga (`*caminho`) | `2.0 🚧` |
| Grupos de rotas com prefixo, eventos e `SkipAuthMethods` | `2.0 🚧` |
| Plugin limitado a caminhos (`IncludePaths`, `ExcludePaths`) | `2.0 🚧` |
| Método `QUERY` (GET com corpo), servidor e cliente | `2.0 🚧` |
| Versões da API (caminho, cabeçalho, query, tipo de mídia), `Deprecation`/`Sunset` | `2.0 🚧` |
| `PathBase` para servidor atrás de proxy num subcaminho | `2.0 🚧` |
| Rota com procedimento anônimo (`Servidor.Get('/ping', procedure ...)`) | `2.0 🚧` (Delphi, FPC 3.3.1) |
| Expressões regulares próprias, tempo linear (`RALRegex`) | `2.0 🚧` |

Ver [Rotas e parâmetros](rotas) e [Rotas avançadas](rotas-avancadas).

## Cliente

| Recurso | Desde |
|---|---|
| Mesmo código para todos os motores (`EngineType`) | 1.0 |
| Vários endereços com troca automática quando um cai | 1.0 |
| Chamada que espera a resposta ou em segundo plano | 1.0 (esperar virou o padrão na `1.2`) |
| Eventos antes e depois de cada tentativa | 1.1 |
| Reaproveitar a conexão entre chamadas | `1.2` |
| HTTP/2 e Android (OkHttp, Kwik, MsQuic) | `1.2` |
| Cliente SOAP 1.1 e 1.2, importando o WSDL | `2.0 🚧` |
| WS-Security UsernameToken (texto e resumo) no cliente e no servidor ([WS-Security](ws-security)) | `2.0 🚧` |
| Cliente MQTT 3.1.1 e 5.0 e MQTT-SN 1.2 e 2.0 | `2.0 🚧` |

Ver [O cliente](cliente).

## Outros

| Recurso | |
|---|---|
| Assistente de novo projeto (Wizard) | ✔ |
| Pacotes separados por motor, banco e compressão | ✔ |
| Conversão de dataset para JSON (`ToJSON`, `DataSetToJSON`) | ✔ |
| XML: leitor, documento com API fluente e caminhos ([XML](xml)) | `2.0 🚧` |
| XML canônico: C14N 1.0 e exclusiva ([XML](xml#forma-canônica-c14n)) | `2.0 🚧` |
| Dataset em XML: DBWare, RAW, DataPacket (ClientDataSet) e ADO ([Storage XML](storage-xml)) | `2.0 🚧` |
| REST pronto sobre tabelas e views: filtros, RQL, ETag, multi-inquilino ([Recursos DBWare](dbware-recursos)) | `2.0 🚧` |
| Migração do REST Dataware | [RESTDW2RAL](lista-plugins) |
