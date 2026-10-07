# Compatibilidade
[Home](home) \> Compatibilidade

Legenda: ✔ testado e compatível · ❌ não funciona · ❔ não testado · — não se aplica ·
`1.2 🚧` em desenvolvimento.

## IDEs

| IDE | Desde a versão do RAL |
|---|---|
| Delphi | 0.9 |
| Lazarus | 0.9 |
| Lazarus Unleashed (fpc-unleashed) | 0.12.5rc1 (oficialmente na 1.1) |
| Oxygene, Blaise FPC, PascalABC.Net | — (no [roadmap](roadmap)) |

## Motores: versões

| Motor | RAL | Servidor/Cliente | Versão da dependência | Delphi | Lazarus/FPC | Lazarus Unleashed |
|---|---|---|---|---|---|---|
| fpHTTP | 0.12+ | S+C | vem com o FPC | — | 2.0+ / 3.0+ | [0.1.1.53+](https://github.com/fpc-unleashed/installer/releases/tag/v0.1.1.53) |
| Indy | 0.12+ | S+C | 10.6.2+ ([atualizar](atualizar_indy)) | 7+ | 2.0+ / 3.0+ | 0.1.1.53+ |
| mORMot2 | 0.12+ | S+C | [2.3 stable+](https://github.com/synopse/mORMot2/releases) | 2009+ | 2.0+ / 3.0+ | 0.1.1.53+ |
| NetHTTP | 0.12+ | C | vem com o Delphi | XE8+ | — | — |
| Sagui | 0.12+ | S | [libsagui 3.5.2+](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external/libsagui) | 2009+ | 2.0+ / 3.0+ | 0.1.1.53+ |
| CGI | 0.12+ | S | servidor da frente (IIS, Apache, nginx) | ✔ | ✔ | ❔ |
| UniGUI | 0.12+ | S | UniGUI | ✔ | — | — |
| MsQuic | `1.2 🚧` | S+C | msquic 2.6.1, versão OpenSSL (branch `external`) | ✔ | ✔ | ❔ |
| OkHttp | `1.2 🚧` | C | okhttp 4.11.0 (jars no repositório) | ✔ (Android) | — | — |
| Kwik | `1.2 🚧` | C | kwik 0.11 (jars no repositório) | ✔ (Android) | — | — |

## Motores: sistemas operacionais

| Motor | Delphi Windows | Delphi Linux | Delphi Android | Lazarus Windows | Lazarus Linux | Unleashed |
|---|---|---|---|---|---|---|
| fpHTTP | — | — | — | ✔ | ✔ | ✔ Win / ❔ Linux |
| Indy | ✔ | ✔ | ❔ | ✔ | ✔ | ❔ |
| mORMot2 | ✔ | ✔ (2.4.14740+) | ❌ (sem suporte do mORMot2) | ✔ | ✔ | ❔ |
| NetHTTP | ✔ | ✔ | ✔ (sem HTTP/2) | — | — | — |
| Sagui | ✔ | ✔ | ❔ | ✔ | ✔ | ❔ |
| MsQuic `1.2 🚧` | ✔ (x64 e x86) | compila, ❔ rodando | ✔ (Android 9+) | ✔ | compila, ❔ rodando | ❔ |
| OkHttp `1.2 🚧` | — | — | ✔ | — | — | — |
| Kwik `1.2 🚧` | — | — | ✔ (Android 8+) | — | — | — |

macOS e iOS: não testados.

## Bibliotecas JSON

| Biblioteca | Delphi | Lazarus | Lazarus Unleashed |
|---|:---:|:---:|:---:|
| DBXJSON | ✔ 2010 ~ XE5 | — | — |
| fpJSON | — | ✔ | ❔ |
| lkJSON | ✔ 7 ~ 2009 | — | — |
| System.JSON | ✔ XE6+ | — | — |
| uJSON | ✔ 7 ~ 2009 | — | — |

## Compressão

| Biblioteca | Delphi | Lazarus | Lazarus Unleashed |
|---|:---:|:---:|:---:|
| deflate, zlib, gzip (nativos) | ✔ | ✔ | ❔ |
| Facebook ZStd | ✔ (só Windows) | ✔ | ❔ |
| Google Brotli | ✔ (só Windows) | ✔ | ❔ |

## Bancos de dados (DBWare)

| Componente de acesso | Delphi | Lazarus | Bancos (`DatabaseType`) |
|---|:---:|:---:|---|
| FireDAC | ✔ (não no Android/iOS) | — | Firebird, SQLite, MySQL, PostgreSQL |
| Zeos 8.0+ | ✔ (só Windows) | ✔ | Firebird, SQLite, MySQL, PostgreSQL |
| SQLDB | — | ✔ | Firebird, SQLite, MySQL, PostgreSQL |

## Veja também
- [Qual motor escolher?](qual-motor)
- [Como instalar as dependências](guia_dependencias)
