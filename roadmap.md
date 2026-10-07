# Roadmap e changelog
[Home](home) \> Roadmap

## Versões

| Versão | Situação | Branch | Destaques |
|---|---|---|---|
| **1.3** | 🚧 em desenvolvimento | `1.3-plugin` | [plugins](plugins), autenticação [Digest e OAuth2](autenticacao), [módulos extensíveis](criar-modulo), [corpo sem cópias](corpo-unico), [certificado automático](certificado-automatico), fila de pedidos ([desempenho](desempenho)) |
| **1.2** | 🚧 em desenvolvimento | `dev` | [HTTP/2](http2), [QUIC](quic) (MsQuic, Kwik), cliente [Android](android) OkHttp, modos do mORMot2 (`smAsync`, `smHttpSys`), pool de conexões do cliente, endurecimento de segurança (cabeçalhos, CORS fechado, `HideErrorDetails`), WebModule com cache e faixas, PBKDF2 |
| **1.1** | lançada em 19/09/2026 | `master` | pool de conexões do banco, fpc-unleashed, login por cookie, pin de certificado no cliente, `OnValidateSQL` |
| **1.0** | lançada em 12/07/2026 | — | cliente e servidor HTTP, Basic, JWT, criptografia P2P, módulos Web, DBWare e Swagger, motores Indy, mORMot2, fpHTTP, Sagui e NetHTTP |

O que muda de uma para outra: [Atualizar de versão](atualizacao).

## Planejado

| Item | Situação |
|---|---|
| HTTP/3 | planejado |
| Módulos SOAP, MQTT e MCP | planejado |
| Motores IOCP/epoll (Delphi-Cross-Socket, AdvancedHTTPServer) | planejado |
| Motor XSocket | iniciado |
| Motor Ararat Synapse | planejado |
| SHA-3 | planejado |
| Qualquer corpo (JSON, formulário) lido por `ParamByName` | parcial: formulário já; JSON com `JSONBodyToParams` (`1.2 🚧`) / `TRALJSONBodyPlugin` (`1.3 🚧`) |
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
