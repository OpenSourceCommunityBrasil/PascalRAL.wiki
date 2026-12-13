[Home](home) \> E-mail
# E-mail

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: iniciante

**Em uma frase:** o pacote de e-mail do RAL monta e lê mensagens (MIME), envia por
SMTP com as técnicas que poupam idas e voltas, guarda numa fila que sobrevive a
reinício, assina com DKIM e recebe e-mail com um servidor SMTP próprio, tudo em Pascal.

**Você vai precisar:** RAL 2.0 com o pacote `RALModuleMailPackage` instalado (e o
`RALModuleMailDsgn` para a IDE). Ele requer o `RALNetPackage` (os sockets do RAL), o
`RALCryptoCurvesPackage` (Ed25519 do DKIM) e o `RALHostingJobQueuePackage` (a fila).
Para TLS, a OpenSSL 1.1 ou 3 ao lado do executável ([dependências](guia_dependencias)).

## Os componentes

| componente | paleta | para |
|---|---|---|
| `TRALMailMessage` | (classe) | a mensagem: remetente, destinatários, assunto, texto, HTML, anexos |
| `TRALSMTPClient` | RAL - Client | enviar por SMTP ([envio](email-envio)) |
| `TRALMailQueue` | RAL - Client Plugins | enviar em segundo plano, com novas tentativas ([envio](email-envio#fila)) |
| `TRALMailRestModule` | RAL - Modules | mandar e-mail por uma rota REST (`POST /mail/send`) ([REST e ação](email-rest)) |
| `TRALSendMail` | ação (categoria RAL) | enviar uma mensagem de um botão ou de um handler ([REST e ação](email-rest#a-ação-tralsendmail)) |
| `TRALDKIMSigner` | RAL - Client Plugins | assinar o que sai com DKIM ([envio](email-envio#dkim)) |
| `TRALSMTPServer` | RAL - Server | receber e-mail ([servidor](email-servidor)) |
| `TRALDKIMVerifier` | RAL - Standalone | conferir a assinatura DKIM do que chega ([servidor](email-servidor#dkim)) |
| `TRALMailVerifier` | RAL - Standalone | SPF, DKIM e DMARC do que chega ([verificação](email-verificacao)) |
| `TRALIMAPClient` | RAL - Client | ler e organizar uma caixa postal por IMAP ([caixa postal](email-caixa)) |
| `TRALPOP3Client` | RAL - Client | baixar e apagar mensagens por POP3 ([caixa postal](email-caixa)) |
| `TRALDNSResolver` | RAL - Client | consultas de DNS (A, AAAA, MX, TXT) com cache ([verificação](email-verificacao#dns)) |
| `TRALMailStore` | RAL - Standalone | caixas postais em disco ([servir caixas](email-caixas-servidor)) |
| `TRALPOP3Server`, `TRALIMAPServer` | RAL - Server | servir as caixas por POP3 e IMAP ([servir caixas](email-caixas-servidor)) |
| `TRALSMIME` | RAL - Standalone | assinar, cifrar, conferir e abrir S/MIME ([S/MIME](email-smime)) |
| `TRALOpenPGP` | RAL - Standalone | assinar, cifrar, conferir e abrir OpenPGP/PGP-MIME ([OpenPGP](email-openpgp)) |

## A mensagem

```pascal
uses RALMailMIME;

var
  vMsg: TRALMailMessage;
begin
  vMsg := TRALMailMessage.Create;
  try
    vMsg.From.Add('vendas@minhaempresa.com.br', 'Vendas');
    vMsg.Recipients.Add('cliente@exemplo.com', 'José da Silva');
    vMsg.CC.Add('gerente@minhaempresa.com.br');
    vMsg.BCC.Add('arquivo@minhaempresa.com.br');
    vMsg.Subject := 'Seu pedido nº 1234';
    vMsg.Text := 'Olá, José.' + sLineBreak + 'Segue a nota fiscal.';
    vMsg.HTML := '<p>Olá, <b>José</b>.</p><p>Segue a nota fiscal.</p>';
    vMsg.Attachments.AddFile('C:\notas\1234.pdf');
    vMsg.SaveToFile('pedido.eml');   // abre no Outlook ou no Thunderbird
  finally
    vMsg.Free;
  end;
end;
```

- Com `Text` e `HTML` a mensagem sai como `multipart/alternative`: cada programa de
  e-mail mostra a versão que sabe mostrar. Só texto sai `text/plain`; imagens inline
  ficam num `multipart/related` em volta do HTML, e os anexos num `multipart/mixed` em
  volta de tudo. Na leitura, o primeiro `text/plain` e o primeiro `text/html` vão para
  `Text` e `HTML`, e as outras partes para `Attachments`.
- `Priority` (`mpHigh`, `mpLow`) escreve `X-Priority` e `Importance`; `mpNormal`, o
  padrão, não escreve nenhum dos dois.
- `Attachments.AddInline(arquivo, 'logo')` põe uma imagem dentro do HTML
  (`<img src="cid:logo">`).
- Acentos no assunto, nos nomes e nos anexos são codificados como as normas pedem
  (RFC 2047 e 2231); o texto vai em quoted-printable, ou em UTF-8 puro quando o
  servidor aceita (`8BITMIME`).
- `Bcc` nunca vai no cabeçalho: só no envelope do envio.
- `LoadFromFile`/`LoadFromStream` leem uma mensagem recebida (`.eml`); um anexo
  grande vai para um arquivo temporário em vez da memória (acima de `SpoolAbove`).
  O bloco de cabeçalhos da mensagem e o de cada parte vão até `MaxHeaderSize` (1 MB de
  fábrica; 0 desliga): acima disso a leitura levanta `ERALException` com o código 6450.
- O nome de um anexo recebido (`FileName`) é só o último componente do que o remetente
  escreveu, sem pastas, drive, caracteres de controle nem pontos e espaços no fim
  (`x.exe.` vira `x.exe`, `..` vira vazio), e com `_` na frente de um nome de
  dispositivo do Windows (`CON`, `NUL`, `COM1`, `con.txt` viram `_CON`, `_NUL`,
  `_COM1`, `_con.txt`);
  `RawFileName` guarda o nome como veio. Mesmo assim, trate o nome como dado de fora:
  `Anexo.SaveToFile(Pasta + Anexo.FileName)` grava dentro de `Pasta`.
- `MessageID` e `Date` vazios são preenchidos quando a mensagem é gravada ou enviada.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| a mensagem chega como lixo (`=C3=A9`) | um programa que exibe o texto cru | abra com um programa de e-mail; o RAL segue a norma |
| anexo chega sem nome | o nome tinha caracteres que o programa do destinatário não entende | ele vem codificado pela RFC 2231; programas antigos ignoram |
| o destinatário vê o Bcc | (não acontece) | o RAL nunca escreve o cabeçalho Bcc |
| `ERALException` 6450 ao ler uma mensagem | o bloco de cabeçalhos passa de `MaxHeaderSize` (1 MB) | aumente `MaxHeaderSize` (ou 0) se a mensagem for legítima |

## Veja também

- [Enviar e-mail](email-envio): `TRALSMTPClient`, fila e DKIM
- [Enviar por REST e por ação](email-rest): a rota `/mail/send` e `TRALSendMail`
- [Receber e-mail](email-servidor): `TRALSMTPServer`
- [Ler a caixa postal](email-caixa): IMAP e POP3
- [Verificar o que chega](email-verificacao): SPF, DKIM e DMARC
- [Fila de jobs](fila-de-jobs): a fila em que a de e-mail se apoia
