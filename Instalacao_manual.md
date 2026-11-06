[Home](home) \> [Instalação](instalacao) \> Instalação Manual
# Instalação Manual

**Em uma frase:** baixar os fontes do RAL e compilar os pacotes na sua IDE.

## 1. Confira as dependências

- A sua IDE é compatível? [Compatibilidade](compatibilidade)
- O motor que você vai usar precisa de algo instalado antes? [Como instalar as dependências](guia_dependencias)

## 2. Baixe os fontes

**Com git (recomendado).** O `--recursive` é obrigatório: ele traz os submódulos
(brotli, zstd e BSON), que ficam vazios sem ele.

```bash
git clone --recursive https://github.com/OpenSourceCommunityBrasil/PascalRAL.git
```

Já clonou sem `--recursive`? Dentro da pasta do RAL:

```bash
git submodule update --init --recursive
```

Usa TortoiseGit, SourceTree ou outro programa? Marque a opção **Recursive** /
**submódulos** ao clonar.

**Sem git (arquivo .zip).** Baixe a versão em
[Releases](https://github.com/OpenSourceCommunityBrasil/PascalRAL/releases).

> [!WARNING]
> O `.zip` **não traz os submódulos**. Se for usar brotli, zstd ou BSON, baixe cada
> um no repositório de origem e coloque em `src\others\pascal_brotli`,
> `src\others\ZSTD` e `src\others\kxBSON`. Na 2.0 🚧 o BSON é do próprio RAL e
> não precisa do `kxBSON`.

Qual versão baixar?

| Branch | O que é |
|---|---|
| `master` | a última versão lançada (hoje, 1.2) |
| `dev` | o que vem depois da 1.2, 🚧 em desenvolvimento |
| `2.0` | a 2.0, 🚧 em desenvolvimento: pastas e pacotes novos, veja [Migrar para a 2.0](migrar-para-2.0) |

## 3. Instale na sua IDE

- [Delphi](instalacao_delphi)
- [Lazarus](instalacao_lazarus)
