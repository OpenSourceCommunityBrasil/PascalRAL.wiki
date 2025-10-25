[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](instalacao_manual) \> [Como instalar as dependências](guia_dependencias) \> [Atualizar o Indy](atualizar_indy) \> Indy DXE3
# Como Atualizar o Indy no Delphi XE3?

## 1) Baixe o código-fonte

Baixe os arquivos do Indy através de algum dos links abaixo:

Link GitHub:

```html

https://github.com/IndySockets/Indy
```

## 2) Remover o Indy:

2.1 Abra o Delphi e no menu

**Component > Install Packages...**

procure pelos pacotes do Indy abaixo e remova-os:

![](https://user-images.githubusercontent.com/26689802/168657150-b89fe541-09be-41fd-b6ee-55cd110214d9.png)

2.2. Feche o Delphi e agora remova os arquivos físicos do Indy na pasta de instalação de sua IDE:

```
Studio\10.0\Bin\IndyCore170.bpl
Studio\10.0\Bin\IndyProtocols170.bpl
Studio\10.0\Bin\IndySystem170.bpl
Studio\10.0\Bin64\IndyCore170.bpl
Studio\10.0\Bin64\IndyProtocols170.bpl
Studio\10.0\Bin64\IndySystem170.bpl
Studio\10.0\source\Indy
Studio\10.0\source\Indy10
Studio\10.0\source\Indyimpl

```

2.3. Ainda dentro da pasta de instalação do Delphi, remova todos os arquivos **indy*** e **id*** das pastas

```
Lib\Win32\debug
Lib\Win32\release
Lib\Win64\debug
Lib\Win64\release

```

## 3) Definir Library Path:

3.1. Agora vamos configurar a library com os paths necessários para os próximos passos:

![](https://user-images.githubusercontent.com/26689802/168660000-72df32f2-1787-4ddf-9b9a-c019aa09f873.png)

3.2. Adicione os seguintes caminhos dentro dos fontes do Indy:

```
\Lib\System
\Lib\Core
\Lib\Protocols

```

## 4) Instalar o Indy

4.1. Agora podemos instalar o Indy, se ao abrir a IDE do Delphi der um erro referente à tentativa de carregar as .BPLs do Indy, basta ignorar o erro que irá abrir a IDE normalmente. Abra o pacote **Indy170.groupproj** dentro de **trunk/lib** da sua pasta do indy

4.2. Abra o Delphi e agora vamos instalar o Indy10. Todos os arquivos estão no pacote localizado em `indy10\trunk\Lib\Indy170.groupproj`, que você descompactou. **É de extrema importância Seguir a ordem dos passos**.

4.3. Após abrir instale na ordem:

4.3.1 Compilar somente: **IndySystem170.bpl**

4.3.2 Compilar somente: **IndyCore170.bpl**

4.3.3 Compilar somente: **IndyProtocols170.bpl**

4.3.4 Compilar e Instalar: **dclIndyCore170.bpl**

4.3.5 Compilar e Instalar: **dclIndyProtocols170.bpl**