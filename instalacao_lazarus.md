[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](Instalacao_manual) \> Lazarus
# Instalação manual no Lazarus

> Vale para a 1.1 em diante · Nível: iniciante

**Em uma frase:** abrir os pacotes `.lpk` do RAL no Lazarus, compilar e instalar.

**Você vai precisar:** os fontes do RAL com os submódulos
([Instalação Manual](Instalacao_manual)) e as dependências do motor que vai usar
([Como instalar as dependências](guia_dependencias)).

> [!NOTE]
> Os pacotes do Lazarus têm nome em minúsculas de propósito: Linux diferencia
> maiúsculas de minúsculas.

## Como abrir, compilar e instalar um pacote

- **Abrir:** `Package > Open Package File (.lpk)...`
- **Compilar:** botão **Compile** da janela do pacote.
- **Instalar:** botão **Use > Install**. O Lazarus pergunta se pode recompilar a
  IDE: responda **Yes**. Ela fecha e abre sozinha.

Dica para vários pacotes: em cada um, **Use > Install** e responda **No** à
recompilação; no fim, `Tools > Build Lazarus with Profile...` recompila a IDE uma
vez só.

## Passo a passo

Os pacotes ficam em `pkg\Lazarus` e subpastas.

| # | Pacote | O que fazer | Obrigatório? |
|---|---|---|---|
| 1 | `pascalral.lpk` | **Compile** | sim |
| 2 | `pascalraldsgn.lpk` | **Compile** e **Install** | sim |
| 3 | um motor, ao menos (tabela abaixo) | **Compile** e **Install** | sim, um |
| 4 | `ralwizardpack.lpk` | **Compile** e **Install** | não: assistente de novo projeto |
| 5 | `Database\raldbpackage.lpk` | **Compile** e **Install** | só para banco de dados ([DBWare](dbware)) |
| 6 | `Database\raldbsqldblink.lpk` ou `Database\raldbzeoslink.lpk` | **Compile** e **Install** | só com o `raldbpackage` |
| 7 | `Database\raldbbson.lpk` | **Compile** e **Install** | só para o formato BSON |
| 8 | `compression\ralbrotlicompress.lpk`, `compression\ralzstdcompress.lpk` | **Compile** e **Install** | só para compressão brotli/zstd |

Os motores ficam em `pkg\Lazarus\Engine`:

| Pacote | Motor | Precisa antes | Servidor | Cliente |
|---|---|---|---|---|
| `fphttpral.lpk` | fpHTTP (vem com o FPC) | nada | sim | sim |
| `indyral.lpk` | Indy | pacote `indylaz` (pelo OPM) | sim | sim |
| `synopseral.lpk` | mORMot2 | pacote `mormot2` | sim | sim |
| `saguiral.lpk` | Sagui | `libsagui` (.dll/.so) junto do programa | sim | não |
| `cgiral.lpk` | CGI (atrás do IIS, Apache, nginx) | pacote `weblaz` (vem com o Lazarus) | sim | não |
| `msquicral.lpk` 🚧 1.2 | QUIC (MsQuic) | `msquic` (.dll/.so) junto do programa | sim | sim |

Para escolher, veja [Qual motor escolher?](qual-motor).

## Só código, sem componentes na paleta

Faça só o **Compile** dos pacotes (sem **Install**) e, no seu projeto,
`Project > Project Inspector > Add > New Requirement` com `pascalral` e o pacote do
motor. Com o `LazProjectGroups` instalado, abra `pkg\Lazarus\PascalRALGroup.lpg` e
compile o grupo inteiro de uma vez.

## Pelo OPM (Online Package Manager)

Ainda não disponível.

## Erros comuns

| Mensagem | Causa | O que fazer |
|---|---|---|
| `Can't find unit IdHTTP` (ou `mormot.*`, `ZConnection`) | o pacote da dependência não está instalado | instale `indylaz`, `mormot2` ou `zcomponent` antes |
| `Broken dependency: ...` ao abrir o pacote | idem | idem |
| a IDE não volta depois de recompilar | erro no meio da recompilação | abra o `lazarus.old.exe` (ou `startlazarus`), veja `Messages` |
| uma unit removida do RAL ainda "aparece" | `.ppu` antigo na pasta `lib` | `Run > Clean up and Build...` no pacote, ou `lazbuild -B pacote.lpk` |

Mais casos: [Problemas comuns](problemas-comuns).

## Veja também
- [Instalação no Delphi](instalacao_delphi)
- [Primeiro servidor e cliente](quick-examples)
