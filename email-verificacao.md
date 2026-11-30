[Home](home) \> [E-mail](email) \> Verificar o que chega
# Verificar o que chega (SPF, DKIM e DMARC)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: avançado

**Em uma frase:** `TRALMailVerifier` diz se uma mensagem recebida pelo seu
[servidor SMTP](email-servidor) veio mesmo de quem diz: SPF (o endereço que enviou pode
enviar por aquele domínio?), DKIM (a assinatura confere?) e DMARC (a política do domínio
do remetente), com o cabeçalho `Authentication-Results` pronto.

**Você vai precisar:** o pacote `RALModuleMailPackage` ([e-mail](email)) e acesso a um
servidor DNS (o do sistema serve).

## No servidor

```pascal
uses RALSMTPServer, RALMailVerifier;

  FVerificador := TRALMailVerifier.Create(Self);
  FVerificador.AuthServId := 'mx.minhaempresa.com.br';

procedure TForm1.MensagemChegou(Sender: TObject; ASession: TRALSMTPSession;
  AEnvelope: TRALSMTPEnvelope; AData: TStream; var ACode: IntegerRAL;
  var AReply: StringRAL);
var
  vRes: TRALMailVerifyResult;
begin
  vRes := TRALMailVerifyResult.Create;
  try
    FVerificador.VerifyMessage(ASession, AEnvelope, AData, vRes);
    if vRes.ShouldReject then
    begin
      ACode := 550;
      AReply := '5.7.1 rejected by DMARC policy';
      Exit;
    end;
    // vRes.AuthenticationResults vai na frente da mensagem gravada
    Gravar(vRes.AuthenticationResults, AData);
  finally
    vRes.Free;
  end;
end;
```

- `SPF`: `pass`, `fail`, `softfail`, `neutral`, `none`, `temperror`, `permerror`
  (RFC 7208, com o limite de 10 consultas de DNS).
- `DKIM`: o resultado de cada assinatura (domínio, seletor, veredito).
- `DMARC`: o domínio do `From` alinhado ao do SPF ou do DKIM aprovado, e a política
  publicada (`DMARCPolicy`, `DMARCDisposition`). O cabeçalho é lido como o
  `TRALMailMessage` lê (até 1 MB), então o `From` julgado é o que o leitor mostra; um
  `From` com vários endereços julga cada domínio, até `MaxAuthorDomains` (4 de
  fábrica; cada domínio custa até duas consultas DNS), e fica com o pior resultado (para
  no primeiro `fail` com `reject`, que já é o pior).
  `ShouldReject` é verdadeiro quando a política manda rejeitar e a mensagem falhou, e
  também quando a mensagem não tem exatamente um `From` que o DMARC consiga julgar (sem
  `From`, dois `From`, endereço sem domínio, mais de `MaxAuthorDomains` domínios de
  autor, decidido sem consulta DNS, cabeçalho de mais de 1 MB): aí `DMARC` é
  `permerror` com `DMARCDisposition` `dmpReject` (RFC 7489 6.6.1).
  `MaxAuthorDomains := 1` recusa todo `From` de dois domínios (o que o Gmail faz).
- `Verify(IP, HELO, MAIL FROM, dados, resultado)` faz o mesmo fora do servidor SMTP.

## DNS

O verificador usa um `TRALDNSResolver` próprio (UDP, com TCP quando a resposta não
cabe, cache pelo TTL). Sem nada configurado, usa os servidores do sistema
(`/etc/resolv.conf` no Linux, a configuração de rede no Windows). Para usar outros,
ligue um `TRALDNSResolver` em `Resolver` e preencha `Servers`.

O "domínio organizacional" do DMARC (o `minhaempresa.com.br` de
`vendas.minhaempresa.com.br`) sai de uma lista dos sufixos comuns (`.com.br`, `.co.uk`
e outros); se o seu caso não estiver nela, responda `OnOrganizationalDomain`.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| tudo `temperror` | o DNS não responde | confira `Servers` ou a rede |
| `spf=softfail` de um parceiro conhecido | o SPF dele não lista o servidor que enviou | é dele corrigir; não rejeite por `softfail` |
| DMARC `fail` com DKIM `pass` | a assinatura é de outro domínio (um serviço de envio) | normal; o remetente precisa assinar com o domínio do `From` |
| `permerror` e `ShouldReject` numa mensagem sem política publicada | a mensagem não tem `From`, tem dois, um endereço sem domínio, ou mais de `MaxAuthorDomains` domínios de autor | é a regra do DMARC para autor ilegível; corrija o remetente |

## Veja também

- [Receber e-mail](email-servidor), [enviar com DKIM](email-envio#dkim)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `MailVerifierExample`: SPF, DKIM e DMARC de uma mensagem recebida ([`Delphi/Console/MailVerifierExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/MailVerifierExample) e [`Lazarus/Console/MailVerifierExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/MailVerifierExample)).
- `DKIMExample`: assinar e verificar DKIM ([`Delphi/Console/DKIMExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/DKIMExample) e [`Lazarus/Console/DKIMExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/DKIMExample)).
