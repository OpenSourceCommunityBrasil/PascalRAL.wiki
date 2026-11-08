# Roadmap e changelog
[Home](home) \> Roadmap

## Versões

| Versão | Situação | Branch | Destaques |
|---|---|---|---|
| **2.0** | 🚧 em desenvolvimento | `2.0` | [plugins](plugins), autenticação [Digest e OAuth2](autenticacao), [módulos extensíveis](criar-modulo), [corpo sem cópias](corpo-unico), [certificado automático](certificado-automatico), fila de pedidos ([desempenho](desempenho)), [servidor](modulo-soap) e [cliente SOAP](cliente-soap), [XML](xml) e [storage XML](storage-xml), [MQTT](mqtt) (cliente, broker, MQTT-SN, ponte REST) |
| **1.2** | lançada em 27/10/2026 | `master` | [HTTP/2](http2), [QUIC](quic) (MsQuic, Kwik), cliente [Android](android) OkHttp, modos do mORMot2 (`smAsync`, `smHttpSys`), pool de conexões do cliente, endurecimento de segurança (cabeçalhos, CORS fechado, `HideErrorDetails`), WebModule com cache e faixas, PBKDF2 |
| **1.1** | lançada em 19/09/2026 | `1.1` | pool de conexões do banco, fpc-unleashed, login por cookie, pin de certificado no cliente, `OnValidateSQL` |
| **1.0** | lançada em 12/07/2026 | — | cliente e servidor HTTP, Basic, JWT, criptografia P2P, módulos Web, DBWare e Swagger, motores Indy, mORMot2, fpHTTP, Sagui e NetHTTP |

O que muda de uma para outra: [Atualizar de versão](atualizacao).

## Planejado

| Item | Situação |
|---|---|
| HTTP/3 | planejado |
| Módulo SOAP | 🚧 feito na 2.0: [servidor](modulo-soap), [cliente](cliente-soap), [WS-Security](ws-security) (UsernameToken) e a [forma canônica](xml#forma-canônica-c14n); assinatura XML ainda não |
| Módulo MQTT | 🚧 feito na 2.0: [cliente](cliente-mqtt), [broker](broker-mqtt), [MQTT-SN](mqtt-sn), [ponte REST](mqtt-rest); MQTT sobre QUIC planejado |
| Módulo MCP | planejado: pacote próprio, como o SOAP |
| Motores IOCP/epoll (Delphi-Cross-Socket, AdvancedHTTPServer) | planejado |
| Motor XSocket | iniciado |
| Motor Ararat Synapse | planejado |
| SHA-3 | planejado |
| Qualquer corpo (JSON, formulário) lido por `ParamByName` | parcial: formulário já; JSON com `JSONBodyToParams` (`1.2`) / `TRALJSONBodyPlugin` (`2.0 🚧`) |
| Compatibilidade com Blaise FPC, Oxygene, PascalABC.Net | planejado |
| Instalador automático | 🚧 em desenvolvimento |
| Zerar warnings e hints | contínuo |

## Changelog

A lista completa, gerada a cada alteração, está no
[CHANGELOG.md](https://github.com/OpenSourceCommunityBrasil/PascalRAL/blob/dev/CHANGELOG.md)
do branch `dev`, separada em *Security*, *Breaking Changes*, *Deprecated*,
*Added*, *Changed*, *Fixed* e *Removed*. As versões publicadas, com os arquivos,
ficam em [Releases](https://github.com/OpenSourceCommunityBrasil/PascalRAL/releases).

<details>
<summary>Versões beta (0.x)</summary>

| Versão | Data |
|---|---|
| 0.12.4 beta | 18/04/2026 |
| 0.12.2 | 25/10/2025 |
| 0.12.1 beta | 11/09/2025, primeira versão pública |

</details>
