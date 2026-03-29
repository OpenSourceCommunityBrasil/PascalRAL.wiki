# Como instalar as dependências
[Home](home) \> [Instalação](instalacao) \> [Instalação Manual](instalacao_manual) \> Como instalar as dependências

## Escolha abaixo a dependência que deseja usar no projeto pra ter maiores detalhes em como instalar:

### Dependências de motores de dados:

<details>
 <summary>mORMot2</summary>

Para esta dependência basta seguir as instruções do próprio repositório: [Instalação mORMot2](https://github.com/synopse/mORMot2?tab=readme-ov-file#installation)

</details><details>
 <summary>sagui</summary>

Para esta dependência, caso esteja usando Delphi, você apenas precisa apontar o path corretamente da subpasta `others` informada na página de [Instalação Manual](instalacao_manual), caso esteja usando Lazarus, só seguir a instalação normalmente. Você vai precisar da .dll ou .so na versão mais recente disponível no branch external daqui do repositório do PascalRAL disponível nesse link [aqui](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external/libsagui) para poder rodar sua aplicação com o sagui.

</details><details>
 <summary>Indy</summary>

Essa dependência precisa estar na versão 10.6.2 ou superior pra funcionar com o PascalRAL, confira [aqui](atualizar_indy) se a sua IDE precisa atualizar o Indy ou se já é compatível

</details><details>
 <summary>fpHttp</summary>

Essa dependência é automaticamente compatível

</details><details>
 <summary>NetHttp</summary>

Essa dependência é automaticamente compatível desde que sua IDE seja da versão apropriada, confira [aqui](compatibilidade)

</details>

### Dependências de componentes de acesso de dados (DAC)
<details>
 <summary>Zeos</summary>

 Para esta dependência, você precisará usar a versão 8.0 ou superior do Zeos, disponível [aqui](https://svn.code.sf.net/p/zeoslib/code-0/trunk)

</details><details>
 <summary>SQLDB</summary>

Essa dependência é automaticamente compatível desde que sua IDE seja da versão apropriada, confira [aqui](compatibilidade)

</details><details>
 <summary>FireDAC</summary>

Essa dependência é automaticamente compatível desde que sua IDE seja da versão apropriada, confira [aqui](compatibilidade)

</details>

### Dependências de bibliotecas de compressão
<details>
 <summary>Brotli (br)</summary>

Para esta dependência você apenas precisa apontar o path corretamente da subpasta `others` informada na página de [Instalação Manual](instalacao_manual), caso esteja usando Delphi e vai precisar da .dll ou .so na versão mais recente disponível no branch external daqui do repositório do PascalRAL disponível nesse link [aqui](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external/brotli)

</details><details>
 <summary>ZStandard (Zstd)</summary>

Para esta dependência você apenas precisa apontar o path corretamente da subpasta `others` informada na página de [Instalação Manual](instalacao_manual), caso esteja usando Delphi e vai precisar da .dll ou .so na versão mais recente disponível no branch external daqui do repositório do PascalRAL disponível nesse link [aqui](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external/zstandard)

</details>

### Outras dependências:
<details>
 <summary>BSON (kxBSON)</summary>

Para esta dependência você apenas precisa apontar o path corretamente da subpasta `others` informada na página de [Instalação Manual](instalacao_manual), caso esteja usando Delphi.

</details>
