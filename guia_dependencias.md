# Como instalar as dependências
[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](Instalacao_manual) \> Como instalar as dependências

**Em uma frase:** o que instalar na IDE (para compilar) e o que levar junto do
programa (para rodar), conforme o motor e os recursos que você usa.

As bibliotecas nativas (`.dll`/`.so`) testadas com o RAL ficam no branch
[`external`](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external)
do repositório.

## Motores

| Motor | Na IDE (para compilar) | Junto do programa (para rodar) |
|---|---|---|
| Indy | Delphi 10.2+: nada. Mais antigos: [atualizar o Indy](atualizar_indy). Lazarus: `indylaz` pelo OPM | para HTTPS: `ssleay32.dll` e `libeay32.dll` (**OpenSSL 1.0.2**; branch `external`, pasta `OpenSSL/Indy (v1.0.2u)`) |
| mORMot2 | o mORMot2 ([instalação oficial](https://github.com/synopse/mORMot2?tab=readme-ov-file#installation)); no Delphi, a variável de ambiente `mormot2` apontando para ele. **`1.2`: só a [2.4 stable](https://github.com/synopse/mORMot2/releases/tag/2.4-stable) (commit `2.4.13372`, o que o `src/mormot.commit.inc` diz)**, com os arquivos estáticos do mesmo release em `static`; o `master` do mORMot2 não compila com a 1.2 e o compilador recusa com a mensagem do [Problemas comuns](problemas-comuns). O [instalador](instalador) baixa a certa e não mexe na cópia que você já tem | nada no Windows; OpenSSL no Linux |
| Sagui | Delphi: a pasta `others` no *library path* (tem a `libsagui.pas`). Lazarus: nada | `libsagui-3.dll` / `libsagui.so.3` (branch `external`, pasta `libsagui`); para HTTPS, a versão com TLS |
| fpHTTP | nada (vem com o FPC) | para HTTPS: a OpenSSL no Windows, `libssl-1_1.dll`/`libcrypto-1_1.dll` ou `libssl-3.dll`/`libcrypto-3.dll` (`-x64` no Win64; o FPC 3.2 só conhece os nomes da 1.x, e o RAL aponta para a 3 quando a 1.x não carrega) - branch `external`, `OpenSSL/openssl-1.1.1w.zip`, ou qualquer OpenSSL 3 |
| NetHTTP | nada (Delphi XE8+) | nada |
| CGI | Lazarus: pacote `weblaz` (vem com o Lazarus) | o servidor web (IIS, Apache, nginx) |
| UniGUI | o UniGUI | o servidor UniGUI |
| MsQuic `1.2` | nada | `msquic.dll` / `libmsquic.so` versão **OpenSSL** (branch `external`, pasta `msquic`) |
| OkHttp `1.2` | nada | 2 jars no APK ([Android](android)) |
| Kwik `1.2` | nada | 5 jars no APK ([Android](android)) |

## Banco de dados (DBWare)

| Componente | Na IDE | Junto do programa (servidor) |
|---|---|---|
| FireDAC | vem com o Delphi (edições que o incluem) | o cliente do banco: `fbclient.dll`, `libpq.dll`, `libmysql.dll`, `sqlite3.dll` |
| Zeos | [Zeos 8.0+](https://sourceforge.net/projects/zeoslib/) instalado | idem |
| SQLDB | vem com o Lazarus | idem |

## Compressão e formatos

| Recurso | Na IDE | Junto do programa |
|---|---|---|
| gzip, deflate, zlib | nada | nada (unit `RALCompressZLib` no `uses`) |
| Brotli | submódulo `src\others\pascal_brotli` ([baixar com `--recursive`](Instalacao_manual)); Delphi: pasta `others` no *library path* (na 2.0 🚧, `compress\brotli` e `others\pascal_brotli`) | a DLL do brotli (branch `external`, pasta `brotli`) |
| ZStandard | submódulo `src\others\ZSTD` (na 2.0 🚧, também `compress\zstd` no *library path*) | a DLL do zstd (branch `external`, pasta `zstandard`) |
| BSON | submódulo `src\others\kxBSON` (na 2.0 🚧, nada: o BSON é do próprio RAL; só `storage\bson` no *library path*) | nada |

## Erros comuns

| O que acontece | Falta |
|---|---|
| `File not found` / `Can't find unit` ao compilar | a dependência na IDE (coluna do meio) |
| `Could not load SSL library` | as DLLs do OpenSSL da versão certa |
| erro ao ligar o servidor citando uma `.dll`/`.so` | a biblioteca ao lado do executável, com o mesmo número de bits (32/64) do programa |

## Veja também
- [Compatibilidade](compatibilidade)
- [Licenças](licencas)
