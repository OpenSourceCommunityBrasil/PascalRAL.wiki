[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](instalacao_manual) \> [Como instalar as dependências](guia_dependencias) \> [Atualizar o Indy](atualizar_indy) \> Indy D7
# Como Atualizar o Indy no Delphi 7?

## 1) Baixe o código-fonte

Baixe os arquivos do Indy através de algum dos links abaixo:

Link GitHub:

```html

https://github.com/IndySockets/Indy
```

## 2) Remover a versão anterior do Indy

2.1 Abra o Delphi e na opção Component > Install Packages procure pelo Indy como mostra na imagem e, em seguida, clique em Remove:

![](https://user-images.githubusercontent.com/26689802/161482880-76123ff5-3a06-46a7-a76d-9d8eebb30c70.png)

2.2. Feche o Delphi pois agora é necessário remover as referências físicas do Indy, vá até a pasta onde você instalou seu Delphi e remova (ou renomeie) os seguintes arquivos:

```
 Bin\indy70.bpl
 Bin\indy70.map
 Bin\dclindy70.bpl
 Bin\dclindy70.map
 Lib\indy.dcp
 Lib\indy.dcu
 Lib\dclindy.dcp
 Lib\dclindy.dcu
 Source\Indy

```

2.3. Agora na pasta **Lib** e **Lib\Debug**, remova todos os arquivos que iniciarem com nome "id", exemplo: **"idBaseComponent.dcu"** e os arquivos que iniciarem por "indy".

## 3) Instalar a nova versão do Indy:

3.1. Feito isso, agora precisamos instalar a versão nova do Indy

3.2. Abra o Delphi e agora vamos instalar o Indy10. Todos os arquivos estão dentro da pasta **Indy10\trunk**, que você descompactou. **É de extrema importância Seguir a ordem dos passos**.

3.2.1. Os pacotes abaixo deverão ser **compilados** somente:

```
\Lib\System\IndySystem70.dpk
\Lib\Core\IndyCore70.dpk
\Lib\Protocols\IndyProtocols70.dpk

```

3.2.2. Os pacotes abaixo você irá **compilar e em seguida instalar**:

```
\Lib\Core\dclIndyCore70.dpk
\Lib\Protocols\dclIndyProtocols70.dpk

```

3.3. Agora precisamos adicionar ao

**LibraryPath** (Tools > Environment Options > Library) o caminho das pastas que serão usadas no processo:

![](https://user-images.githubusercontent.com/26689802/161483458-d60c60cb-1006-4ac3-9ffc-587e9a166df6.png)

3.3.1. Pastas do Indy que você descompactou em indy10\trunk:
```
\Lib\System
\Lib\Core
\Lib\Protocols
```
