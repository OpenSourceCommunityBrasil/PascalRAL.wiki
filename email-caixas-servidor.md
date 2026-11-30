[Home](home) \> [E-mail](email) \> Servir caixas postais
# Servir caixas postais (POP3 e IMAP)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: avançado

**Em uma frase:** com `TRALMailStore`, `TRALPOP3Server` e `TRALIMAPServer` a sua
aplicação guarda as mensagens que o [servidor SMTP](email-servidor) recebe e as entrega
a qualquer programa de e-mail (Thunderbird, Outlook, o celular) por POP3 e IMAP.

**Você vai precisar:** o pacote `RALModuleMailPackage` ([e-mail](email)); um certificado
para TLS (arquivo PEM ou o [certificado automático](certificado-automatico)) e a
OpenSSL ao lado do executável.

## Montando

```pascal
uses RALSMTPServer, RALMailStore, RALPOP3Server, RALIMAPServer;

  FCaixas := TRALMailStore.Create(Self);
  FCaixas.Folder := 'C:\MeuApp\caixas';

  FSMTP.OnMessage := MensagemChegou;           // o TRALSMTPServer de "Receber e-mail"

  FIMAP := TRALIMAPServer.Create(Self);        // 143 (STARTTLS) e 993 (TLS)
  FIMAP.Store := FCaixas;
  FIMAP.SSL.CertFile := 'C:\MeuApp\cert.pem';
  FIMAP.SSL.KeyFile := 'C:\MeuApp\key.pem';
  FIMAP.SSL.Enabled := True;
  FIMAP.Users.Add('ana=senha');
  FIMAP.Active := True;

  FPOP3 := TRALPOP3Server.Create(Self);        // 110 (STLS) e 995 (TLS)
  FPOP3.Store := FCaixas;
  ...                                          // as mesmas propriedades
  FPOP3.Active := True;

procedure TForm1.MensagemChegou(Sender: TObject; ASession: TRALSMTPSession;
  AEnvelope: TRALSMTPEnvelope; AData: TStream; var ACode: IntegerRAL;
  var AReply: StringRAL);
var
  vInt: Integer;
begin
  // na caixa de entrada de cada destinatário que é seu
  for vInt := 0 to AEnvelope.Recipients.Count - 1 do
  begin
    AData.Position := 0;
    FCaixas.Deliver(UsuarioDe(AEnvelope.Recipients[vInt]), AData);
  end;
end;
```

## O armazenamento

- Uma pasta por usuário e uma por caixa postal, um arquivo por mensagem e um índice
  com os UIDs e as marcações. Reiniciar o programa mantém tudo, com os mesmos UIDs.
- O índice é gravado num arquivo novo e trocado de uma vez: um programa que cai no meio
  não corrompe a caixa; se o índice se perder, ele é refeito a partir das mensagens.
  Entre uma gravação e outra, cada mudança (mensagem entregue, marcação, exclusão) só
  acrescenta uma linha num diário (`index.log`) ao lado do índice; ao abrir a caixa, o
  diário é repassado e o índice regravado inteiro. Por isso marcar como lida uma
  mensagem de uma caixa com 100 mil custa uma linha, não o índice todo, e um FETCH de
  muitas mensagens grava o `\Seen` delas de uma vez.
- As assinaturas (LSUB) ficam em UTF-8 no disco: caixas com nomes em qualquer língua
  voltam iguais.
- Os métodos (`Append`, `Deliver`, `ListMessages`, `OpenMessage`, `CopyMessages`,
  `MoveMessages`, `Expunge`...) servem também para o seu próprio código: um painel web
  que mostra a caixa, por exemplo.
- Uma pasta de armazenamento é de **um** processo só.

## Os servidores

- **IMAP** (IMAP4rev2 e rev1): pastas, busca, marcações, cópia, `MOVE`, `IDLE` (o
  programa de e-mail é avisado em menos de um segundo quando chega mensagem), `UIDPLUS`.
  A lista completa que o `CAPABILITY` anuncia: `SASL-IR`, `LITERAL+`, `UIDPLUS`, `MOVE`,
  `IDLE`, `UNSELECT`, `ENABLE`, `ID`, `NAMESPACE`, `CHILDREN` e `UTF8=ACCEPT`, mais
  `STARTTLS` e os `AUTH=` do momento. Uma mensagem que o `TRALSMTPServer` entrega
  (`Store.Deliver`) chega aos clientes da caixa como `EXISTS`, e na hora para quem está em
  `IDLE`.
- **POP3**: lista, baixa e apaga; o que foi marcado para apagar só some quando o
  programa encerra a sessão.
- **Login**: como no servidor SMTP, passa pelos [plugins de autenticação](autenticacao)
  e de [segurança](seguranca) do servidor; sem plugin, vale `Users`. SCRAM-SHA-256 é
  aceito sem TLS (a senha não atravessa a rede); PLAIN, LOGIN e USER/PASS só com TLS.
  Com plugin de autenticação, a caixa aberta é a do usuário que o plugin provou. Com
  `PasswordIsToken`, esse usuário é o valor da claim `TokenUserClaim` do token (`email`
  de fábrica, o que Thunderbird, Outlook e os provedores de identidade usam; o `sub`
  deles é um id): o usuário do `LOGIN` tem de ser esse valor, byte a byte (o token do
  bob não abre a caixa da alice). Um token sem a claim, ou com `email_verified` falso,
  vale pelo `sub`; `TokenUserClaim` vazio usa sempre o `sub` (para caixas com o nome do
  `sub` de tokens que também têm `email`, ponha `'sub'`). Um token que não nomeia
  ninguém não entra. `Users` diferencia maiúsculas: `alice=senha` não aceita `Alice`.
  `MaxAuthFailures` (10; 0 desliga) fecha a conexão depois de tantos logins errados.
- **Conexões que não seguem as regras**: `SendTimeout` (5 minutos; 0 desliga) fecha a
  conexão cujas respostas não andam; com 1 MB esperando, o servidor para de ler.
  Uma linha de comando sem fim depois de 256 KB recebe `* BYE command too long` no
  IMAP (`-ERR line too long` no POP3, a partir de 2 KB) na hora, e a conexão fecha
  depois de a resposta sair: o servidor encerra o envio e descarta o que o cliente
  ainda mandar por até 2 s, para o Windows não derrubar a conexão com a resposta no
  caminho.
  `CommandTimeout` (30 minutos) conta o tempo sem byte nenhum nos dois sentidos e vale
  também para o `IDLE`: o RFC 2177 deixa o servidor encerrar o IDLE parado depois de 30
  minutos, e os programas de e-mail o renovam a cada 29. Um download lento que anda não
  cai. Um `SEARCH` aninha no máximo 256 níveis e tem no máximo 1000 chaves (`BAD`
  acima); o `LIST` aceita qualquer padrão de `*` e `%` sem travar o servidor. Um
  `APPEND` pode mandar o nome da caixa como literal (nomes UTF-8 com `UTF8=ACCEPT`).
- O verbo **"Testar portas"** (clique direito) diz se as portas abrem e se o
  certificado carrega.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| o Thunderbird não aceita o certificado | certificado autoassinado ou de outro nome | um certificado do domínio ([certificado automático](certificado-automatico)) |
| "Login failed" com a senha certa | PLAIN/LOGIN numa porta sem TLS | use 993/995, ou STARTTLS |
| duas instâncias do programa e mensagens sumindo | duas aplicações na mesma pasta | uma pasta por processo |

## Veja também

- [Receber e-mail](email-servidor), [ler a caixa postal](email-caixa)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `POP3ServerExample`: caixa de correio servida por POP3 ([`Delphi/Console/POP3ServerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/POP3ServerExample) e [`Lazarus/Console/POP3ServerExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/POP3ServerExample)).
