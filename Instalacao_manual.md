[Home](home) \> [Instalação](instalacao) \> Instalação Manual
# Instalação Manual

### 1. Primeiramente você precisa identificar se sua IDE possui todas as dependências:

 - [Compatibilidade](compatibilidade)
 - [Como instalar as dependências](guia_dependencias)
***
### 2. Confirmado que sua IDE possui todas as dependências necessárias, só seguir os passos abaixo para instalar o pacote:

1. Baixar o código-fonte:
   1. Baixar os arquivos usando um cliente de controle de versão, ajustando seu cliente git pra incluir a opção `--recursive` pra conseguir baixar todos os submódulos:

https:

```bash
https://github.com/OpenSourceCommunityBrasil/PascalRAL
```

SSH:

```bash
git@github.com:OpenSourceCommunityBrasil/PascalRAL.git
```

   2. Caso prefira baixar os fontes compactados (zipados) use um dos links abaixo:

> [!WARNING]  
> Arquivo zipado não traz os submódulos, precisa baixar manualmente nos repositórios de destino

```bash
https://github.com/OpenSourceCommunityBrasil/PascalRAL/releases
```

```bash
https://github.com/OpenSourceCommunityBrasil/PascalRAL/archive/refs/heads/master.zip
```

2. Seguir as instruções de acordo com a IDE:

 * [Delphi](instalacao_delphi)
 * [Lazarus](instalacao_lazarus)
