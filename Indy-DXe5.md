[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](instalacao_manual) \> [Como instalar as dependências](guia_dependencias) \> [Atualizar o Indy](atualizar_indy) \> Indy DXE5
# Como Atualizar o Indy no Delphi XE5?

## 1) Baixe o código-fonte

Baixe os arquivos do Indy através de algum dos links abaixo:

Link GitHub:

```html

https://github.com/IndySockets/Indy
```

## 2) Remover a versão anterior do Indy

Abra o Delphi XE5 e na opção Component > Install Packages procure pelo Indy como mostra na imagem e, em seguida, clique em Remove em cada um deles:

![](https://user-images.githubusercontent.com/26689802/201775401-9625946d-2f7c-45c0-a8de-1121e9a3f833.png)

2.2 Feche o Delphi e agora remova os arquivos físicos do Indy nas pastas abaixo da instalação de sua IDE:

```
Studio\12.0\Bin
Studio\12.0\Bin64
Studio\12.0\source\Indy
Studio\12.0\source\Indy10
Studio\12.0\source\Indyimpl
Studio\12.0\lib\win32\debug
Studio\12.0\lib\win32\release
Studio\12.0\lib\win64\debug
Studio\12.0\lib\win64\release

```

⚠ Os arquivos do Indy começam por Indy ou Id alguma coisa.

## 3) Definindo LibraryPath do Indy

Agora precisamos adicionar ao **LibraryPath** (Tools > Environment Options > Library) o caminho das pastas que serão usadas no processo:

```
indy10\trunk\Lib\System
indy10\trunk\Lib\Core
indy10\trunk\Lib\Protocols

```

## 4) Instalar a nova versão do Indy:

4.1. Abra o Delphi e agora vamos instalar o Indy10. Todos os arquivos estão no pacote localizado em `indy10\trunk\Lib\Indy190.groupproj`, que você descompactou. **É de extrema importância Seguir a ordem dos passos**.

4.2. ⚠ Mude o Target Platforms para Win32 se caso pra você aparecer [[IndyXXXX190.so](http://indyxxxx190.so/)](http://indyxxxx190.so/)!
4.3. Após abrir instale na ordem:

4.3.1 Compilar somente: **IndySystem190.bpl**

4.3.2 Compilar somente: **IndyCore190.bpl**

4.3.3 Compilar somente: **IndyProtocols190.bpl**

4.3.4 Compilar e Instalar: **dclIndyCore190.bpl**

4.3.5 Compilar e Instalar: **dclIndyProtocols190.bpl**