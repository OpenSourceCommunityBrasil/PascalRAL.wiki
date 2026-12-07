[Home](home) \> [E-mail](email) \> OpenPGP
# Assinar e cifrar com OpenPGP

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** `TRALOpenPGP` assina, cifra, confere e abre mensagens PGP/MIME e
dados com chaves OpenPGP, no formato do GnuPG, do Thunderbird e do Kleopatra.

**Você vai precisar:** o pacote `RALModuleMailPackage` ([e-mail](email)) e as chaves:
a sua (com a parte secreta) e a pública de cada destinatário, em texto `-----BEGIN PGP
...` ou em arquivo. Não precisa do GnuPG instalado nem de OpenSSL.

## Chaves

```pascal
uses RALMailMIME, RALOpenPGP;

  FPGP := TRALOpenPGP.Create(Self);
  FPGP.KeyFile := 'C:\MeuApp\minha-chave.asc';     // exportada do GnuPG ou gerada pelo RAL
  FPGP.Passphrase := 'frase-da-chave';
  FPGP.KeyRing.ImportFile('C:\MeuApp\clientes.asc'); // as públicas dos destinatários
```

- `KeyRing` guarda as chaves: `Import` (texto), `ImportFile`, `ImportBytes`; `Find`
  (impressão digital, ID ou e-mail), `FindByEmail`.
- Ao importar, cada autoassinatura é verificada: um user ID sem certificação válida da
  chave primária e uma subchave sem vínculo válido ficam de fora, uma revogação que
  não confere é ignorada, e um certificado sem nenhuma autoassinatura válida não entra.
  Uma subchave só assina quando o vínculo traz a assinatura de volta dela (0x19), como
  o GnuPG faz.
- Gerar uma chave nova: `KeyRing.GenerateEd25519('Ana <ana@exemplo.com>', ...)` (chave
  curta, o padrão do GnuPG atual) ou `GenerateRSA` (3072 bits); exporte e publique a
  parte pública.
- Chave secreta protegida por frase-senha: `Passphrase`.

## Assinar, cifrar, abrir

```pascal
  FPGP.Sign(vMsg, vSaida);                    // multipart/signed (PGP/MIME)
  FPGP.Encrypt(vMsg, vSaida);                 // para os destinatários da mensagem, pelo e-mail
  FPGP.SignAndEncrypt(vMsg, vSaida);

  FPGP.Open(vRecebida, vMsg, vInfo);          // decifra e confere
  if vInfo.Signed and not vInfo.SignatureValid then
    Avisar('assinatura inválida');
```

- `Encrypt` e `SignAndEncrypt` sem lista de destinatários procuram no `KeyRing` a chave
  de cada endereço de `To`, `Cc` e `Bcc`; há também a forma com a lista de chaves.
- `EncryptToSelf` cifra também para a sua chave (para abrir a cópia guardada).
- `TRALPGPInfo` diz se veio assinada e se confere (`SignatureValid`), quem assinou
  (`SignerEmail`, `SignerFingerprint`, `SignerKnown`), se a chave expirou ou foi
  revogada, e se veio cifrada.
- Uma mensagem pode trazer um pacote comprimido (um só; comprimido dentro de comprimido
  é recusado), descomprimido até `MaxDecompressedSize` (256 MB de fábrica; 0 deixa só o
  `RALMaxDecompressedSize` do processo): acima disso a leitura levanta `ERALOpenPGP`
  com o código 6451.
- Para dados fora de e-mail (um arquivo, um texto): `SignData`, `EncryptData`,
  `DecryptData`, `VerifyDetached` e `VerifyClearSigned` (o texto
  `-----BEGIN PGP SIGNED MESSAGE-----`).

## Chaves v6 e pós-quânticas

O RAL lê e escreve o OpenPGP da RFC 9580 (chaves v6, dados cifrados SEIPD v2 com AEAD
EAX/OCB/GCM, SKESK v6 com Argon2) e as chaves pós-quânticas da RFC 9980.

```pascal
  FPGP.KeyVersion := pkv6;                    // pkv4 (o padrão) é o que o GnuPG 2.4 lê
  FPGP.KeyKind := pkkEd25519PostQuantum;      // ML-DSA-65+Ed25519 e ML-KEM-768+X25519
  FPGP.Passphrase := 'frase-da-chave';
  Cert := FPGP.GenerateKey('Ana <ana@exemplo.com>');
  ShowMessage(string(Cert.PublicText));       // publique a parte pública
```

| `KeyKind` | assina | cifra | versão |
|---|---|---|---|
| `pkkEd25519` | Ed25519 | X25519 | v4 ou v6 |
| `pkkEd448` | Ed448 | X448 | só v6 |
| `pkkEd25519PostQuantum` | ML-DSA-65 + Ed25519 (v6) ou Ed25519 (v4) | ML-KEM-768 + X25519 | v4 ou v6 |
| `pkkEd448PostQuantum` | ML-DSA-87 + Ed448 | ML-KEM-1024 + X448 | só v6 |
| `pkkSLHDSA128s`, `128f`, `256s` | SLH-DSA-SHAKE | ML-KEM + X25519 / X448 | só v6 |
| `pkkRSA` | RSA 3072 | RSA | só v4 |

- `EncryptFormat` escolhe o pacote cifrado: por padrão (`pgfAuto`) v2 (AEAD) só quando todos
  os destinatários têm chave v6, senão v1 (CFB + MDC) que o GnuPG lê. `AEAD` escolhe o modo
  (OCB por padrão).
- `Password` cifra só com senha (SKESK), sem chave.
- Uma assinatura pós-quântica composta vale só quando as duas partes (EdDSA e ML-DSA) conferem.
  A de SLH-DSA é grande (até 29 KB) e a geração com SLH-DSA-256s leva alguns segundos.
- O GnuPG 2.4 não lê v6 nem as chaves pós-quânticas: para trocar mensagens com ele, fique
  com `pkv4` e `pkkEd25519`.

## O que fica de fora

- Os pacotes AEAD/OCB que o GnuPG 2.4 usa com chaves que os anunciam: chaves do GnuPG
  com preferência AEAD precisam de `setpref` sem AEAD para o RAL abrir o que elas cifram.
- DSA, ElGamal, curvas NIST, BZip2; dados cifrados v2 em fluxo (o v2 é lido inteiro
  em memória); o pacote de preenchimento (padding) na escrita.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "sem chave pública para ..." | a chave pública do destinatário não está no `KeyRing` | importe a chave dele |
| não abre uma mensagem do GnuPG 2.4 | cifrada com AEAD (OCB) | no GnuPG: `gpg --edit-key <id>` e `setpref` sem AEAD |
| "a chave secreta é protegida" ao assinar | chave secreta protegida sem `Passphrase` | informe a frase-senha |

## Veja também

- [S/MIME](email-smime), [enviar e-mail](email-envio)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `OpenPGPExample`: OpenPGP: assinar e cifrar ([`Delphi/Console/OpenPGPExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/OpenPGPExample) e [`Lazarus/Console/OpenPGPExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/OpenPGPExample)).
