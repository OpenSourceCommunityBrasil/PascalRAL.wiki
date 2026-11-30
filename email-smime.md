[Home](home) \> [E-mail](email) \> S/MIME
# Assinar e cifrar com S/MIME

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** `TRALSMIME` assina e cifra mensagens com certificado digital
(S/MIME 4.0), no formato que Outlook, Thunderbird e Apple Mail entendem, e confere e
abre as que chegam assinadas ou cifradas.

**Você vai precisar:** o pacote `RALModuleMailPackage` ([e-mail](email)) e um
certificado de e-mail com a chave privada (arquivo PFX/P12, ou PEM). Não precisa de
OpenSSL: a criptografia é do próprio RAL.

## Assinar

```pascal
uses RALMailMIME, RALSMIME;

  FSMIME := TRALSMIME.Create(Self);
  FSMIME.PFXFile := 'C:\MeuApp\certificado.pfx';
  FSMIME.PFXPassword := 'senha';

  vSaida := TMemoryStream.Create;
  try
    FSMIME.Sign(vMsg, vSaida);                  // multipart/signed
    vSaida.Position := 0;
    FSMTP.SendRaw('vendas@minhaempresa.com.br', vDestinatarios, vSaida);
  finally
    vSaida.Free;
  end;
```

## Cifrar

Para cifrar, você precisa do certificado (só a parte pública) de cada destinatário:

```pascal
  FSMIME.Encrypt(vMsg, [vCertCliente], vSaida);   // TRALX509Certificate; ou SignAndEncrypt
  FSMIME.Encrypt(vMsg, TextoPEMDosCertificados, vSaida); // ou os certificados em PEM
```

- `Cipher`: AES-256-CBC (o que todo programa abre) ou AES-GCM (S/MIME 4.0, mais
  moderno; nem todo programa antigo abre).
- `KeyTransport`: RSA-OAEP (recomendado) ou o RSA antigo, para destinatários velhos.
- `EncryptToSelf` cifra também para o seu certificado, para você conseguir abrir a
  cópia que guardou.

## Abrir o que chega

```pascal
var
  vInfo: TRALSMIMEInfo;
begin
  FSMIME.Open(vRecebida, vMsg, vInfo);   // decifra e confere, em qualquer ordem
  if vInfo.Signed and not vInfo.Valid then
    Avisar('assinatura inválida: ' + vInfo.Error);
```

`TRALSMIMEInfo` diz se veio assinada (`Signed`, `SignatureValid`), se o certificado do
assinante vale agora (`CertificateValid`: a data `signingTime` é só a palavra do
assinante e não conta), se ele é confiável (`ChainTrusted`), se o `Sender`, ou cada
endereço do `From`, da mensagem aberta (também os que vêm de dentro da parte assinada)
é um endereço do certificado (`FromMatches`), quem assinou (`SignerSubject`,
`SignerEmail`) e se veio cifrada (`Encrypted`, `ContentCipher`). **Só `Valid` diz que a
mensagem pode ser acreditada**: ele exige as quatro coisas, então sem
`TrustedCertificates` nenhuma assinatura é `Valid` (a assinatura pode conferir, mas
qualquer um faz um certificado autoassinado com o e-mail de outro).

`ChainTrusted` é verdadeiro quando o certificado do assinante está em
`TrustedCertificates` (confiança direta), ou quando ele pode assinar e-mail
(`keyUsage` com digitalSignature ou nonRepudiation e `extKeyUsage` com
emailProtection, quando existem) e chega a um certificado confiável por autoridades
que podem emitir (`basicConstraints` cA, `keyCertSign`, `pathLenConstraint`), como a
RFC 5280 pede. Um certificado comum emitido pela sua autoridade não emite outros. Os
certificados de `RALCreateCertificate` têm `extKeyUsage` serverAuth: para usá-los no
S/MIME, confie neles diretamente.

## O que fica de fora

- Certificado no repositório do Windows e token A3 (PKCS#11): por enquanto só arquivo
  PFX ou PEM.
- PFX antigos com 3DES (o padrão até a OpenSSL 1.1): exporte de novo com AES
  (`openssl pkcs12 -export ... -certpbe AES-256-CBC -keypbe AES-256-CBC`).
- Chaves EC, assinaturas PSS, listas de revogação (CRL) e OCSP.
- O assunto (`Subject`) vai em claro, como em quase todo programa de e-mail.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| `ERALSMIME` ao ler o PFX | PFX com 3DES | exporte de novo com AES (acima) |
| o destinatário não consegue abrir | AES-GCM num programa antigo | `Cipher` AES-256-CBC |
| `ChainTrusted` falso com assinatura válida | a autoridade não está em `TrustedCertificates`, ou o certificado do assinante não é para e-mail (`extKeyUsage` sem emailProtection) | inclua o certificado da autoridade; para um certificado sem emailProtection, confie nele diretamente |
| `Valid` falso, `SignatureValid` verdadeiro, sem `TrustedCertificates` | desde a 2.0 nada é `Valid` sem certificado confiável | preencha `TrustedCertificates` |
| `FromMatches` falso | o `From` da mensagem não é um endereço do certificado (a mensagem foi reenviada com outro remetente, ou o certificado é de outro endereço) | não trate a mensagem como sendo do `From` |

## Veja também

- [Enviar e-mail](email-envio), [DKIM](email-envio#dkim)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `SMIMEExample`: S/MIME: assinar e cifrar ([`Delphi/Console/SMIMEExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/SMIMEExample) e [`Lazarus/Console/SMIMEExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/SMIMEExample)).
