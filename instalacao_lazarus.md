[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](instalacao_manual) \> Lazarus
# Instalação Manual Lazarus

> [!NOTE]
> Por padrão os pacotes do Lazarus são todos em lowercase para evitar problemas relacionados a caracteres maiúsculos/minúsculos de sistema operacional que são case-sensitive.
    
1. Pacotes obrigatórios:
   Os pacotes de instalação se encontram em `(PascalRAL)\pkg\Lazarus`
    
   1. Abra o pacote principal `pascalral.lpk`, compile somente.
   2. Abra o pacote `pascalraldsgn.lpk` compile e instale.
   3. Abra o pacote da lib de acesso a internet de sua preferência, localizados em `(PascalRAL)\pkg\Lazarus\Engine`:
      - **Indy** > `indyral.lpk`, compile e instale
      - **Synopse mORMot2** > `synopseral.lpk`, compile e instale
      - **FpHttp** > `fphttpral.lpk`, compile e instale
      - **Sagui** > `saguiral.lpk`  (necessário libsagui-3.dll), compile e instale
    
2. Pacotes opcionais:
   1. DBWare: Instalação dos DBWares, localizados em `(PascalRAL)\pkg\Lazarus\Database`:
      1. Abra, compile e instale o pacote `raldbpackage.lpk`
      2. Abra, compile e instale o pacote DAC de acordo com sua preferência:
         - **SQLDB** > `ralsqldblink.lpk`
         - **Zeos** > `ralzeoslink.lpk`
    
   2. Compressão: instalação das bibliotecas de compressão, localizadas em `(PascalRAL)\pkg\Lazarus\compression`:
      - **Brotli** > Abra, compile e instale `ralbrotlicompress.lpk`
      - **ZStd** (Facebook) > Abra, compile e instale `ralzstdcompress.lpk`
    
   3. BSON: Instalação do manipulador dos dados em formato BSON, localizado em `(PascalRAL)\pkg\Lazarus\Database`:
      - Abra, compile e instale o pacote `raldbbson.lpk`

## Instalação Runtime, sem instalar componentes não-visuais:
Só seguir os passos anteriores, sem instalar os pacotes, apenas compilar.

Alternativamente, basta abrir o .lpg se tiver o instalado o `LazProjectGroups` e mandar compilar tudo ou somente aquilo que você quiser usar.

## Via OPM (Online Package Manager) <ainda não disponível>
 - Abra o OPM e escolha os pacotes que deseja instalar, é necessário escolher, no mínimo, o pacote principal `pascalral.lpk` e algum motor de dados para poder usar o mínimo necessário do projeto