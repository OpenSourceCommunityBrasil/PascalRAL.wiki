# Termos de licença
[Home](home) \> Licenças

**Em uma frase:** o RAL é MIT; cada dependência que você usa tem a sua licença, e a
que vai junto do seu programa precisa ser respeitada.

## O próprio RAL

**MIT**: use, altere e venda à vontade, mantendo o aviso de copyright
([LICENSE](https://github.com/OpenSourceCommunityBrasil/PascalRAL/blob/master/LICENSE)).

## Dependências

| Dependência | Usada por | Licença | Atenção |
|---|---|---|---|
| Indy | motor Indy | [Indy Modified BSD](https://www.indyproject.org/license/bsd) ou [MPL 1.1](http://www.mozilla.org/MPL/MPL-1.1.html), à escolha | atribuição |
| mORMot2 | motor mORMot2 | [MPL 1.1 / GPL 2 / LGPL 2.1](https://github.com/synopse/mORMot2/blob/master/LICENCE.md) | |
| fpHTTP, fpJSON (FCL) | motor fpHTTP, JSON no Lazarus | LGPL modificada do FPC (com exceção de link estático) | |
| libsagui | motor Sagui | [LGPL 2.1](https://github.com/risoflora/libsagui?tab=LGPL-2.1-1-ov-file) | biblioteca dinâmica: substituível pelo usuário |
| NetHTTP, System.JSON, FireDAC | Delphi | a licença do seu Delphi | |
| msquic `1.2` | motor MsQuic | MIT (o OpenSSL/quictls dentro: Apache 2.0) | os textos vão junto da DLL |
| OkHttp `1.2` | motor OkHttp | Apache 2.0 | |
| Kwik, agent15 `1.2` | motor Kwik | **LGPL v3** | cláusula de *relink*: avalie antes de distribuir um app fechado |
| hkdf, siphash `1.2` | motor Kwik | Apache 2.0 | |
| OpenSSL 1.0.2 / 1.1.1 | HTTPS (Indy, fpHTTP, mORMot2 Linux) | licença OpenSSL/SSLeay | atribuição |
| OpenSSL 3.x | HTTPS | Apache 2.0 | |
| Brotli (Google) | compressão br | MIT | |
| pascal_brotli | compressão br | MIT | |
| Zstandard (Facebook) | compressão zstd | BSD (ou GPL 2) | |
| kxBSON | formato BSON (1.x; a 2.0 tem o próprio) | MIT | |
| lkJSON | JSON no Delphi 7~2009 (1.x) | [BSD](https://sourceforge.net/projects/lkjson/) | |
| uJSON | JSON no Delphi 7~2009 (1.x) | [MIT](https://sourceforge.net/projects/is-webstart/) | |
| Zeos | DBWare | LGPL 2.1 | |

> [!NOTE]
> Esta tabela é um guia, não aconselhamento jurídico. Confira o texto de cada
> licença na versão que você distribui.
