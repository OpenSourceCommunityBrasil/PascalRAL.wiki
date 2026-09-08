# Configurar HTTPS no Servidor RAL
[Home](home) \> Configurar HTTPS no RAL

Antes de configurarmos o nosso servidor pra responder HTTPS precisamos saber se é windows ou linux, se temos acesso à VM ou se é por linha de comando e o tipo do certificado:

[Criar e configurar um Certificado](criar-certificado)

Agora com o conhecimento acerca do certificado, precisamos determinar a forma de vincular esse certificado ao nosso servidor RAL:

Existem 2 formas de configurar HTTPS no Servidor RAL: Internamente e externamente

- Internamente o processo é feito atribuindo o certificado diretamente no motor da sua aplicação feita com o RAL, dependendo do motor é preciso fazer essa atribuição de uma forma diferente

Configurar HTTPS internamente <não disponível no momento>

- Externamente, o processo é feito através de uma espécie de aplicação “porteira” quem vai fazer o papel de pegar as requisições e redirecionar pra aplicação servidora interna.

[Configurar HTTPS externamente](https-externo)

# HTTPS no Cliente RAL
 - [Como funciona o HTTPS no cliente RAL](https-cliente-ral)