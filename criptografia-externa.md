# Criptografia ponto a ponto (AES)
[Home](home) \> Criptografia ponto a ponto

> Vale para a 1.1 em diante · Nível: intermediário

**Em uma frase:** além do HTTPS, o cliente e o servidor RAL podem cifrar o **corpo**
dos pedidos e respostas com AES e uma chave que só os dois conhecem.

**Quando usar:** quando o corpo passa por intermediários que abrem o HTTPS (proxy,
balanceador, nginx) e você não quer que eles leiam os dados. Para o resto, o
[HTTPS](https) basta.

## Ligar

A **mesma chave** dos dois lados.

| Lado | Até a 1.2 | A partir da `2.0 🚧` |
|---|---|---|
| Servidor | `Servidor.CriptoOptions.CriptType := crAES256;` e `CriptoOptions.Key := 'chave'` | plugin `TRALCriptoPlugin`, `Key := 'chave'` ([Plugins](plugins)) |
| Cliente | `Cliente.CriptoOptions.CriptType := crAES256;` e `Cliente.CriptoOptions.Key := 'chave'` | igual |

Tipos: `crAES128`, `crAES192`, `crAES256` (CBC, padding PKCS#7). O servidor responde
no tipo que o cliente aceitar.

Na `2.0 🚧`, com `Key` preenchida, a cifra é **exigida** nos dois sentidos: o servidor
responde 415 a um corpo em claro e 406 a um pedido sem `Accept-Encription`, e o cliente
recusa uma resposta abaixo de 400 em claro (`ecCryptAnswerPlain`), como a de um proxy
que tirou a cifra. Para aceitar também o claro: `TRALCriptoPlugin.Required := False` no
servidor e `CriptoOptions.Required := False` no cliente.

### Chave derivada (PBKDF2) `1.2`

Com uma chave curta, ligue nos **dois** lados (é global do programa):

```pascal
RALCriptoKeyDerivation := rkdPBKDF2; // unit RALCriptoAES
```

Cada tentativa de adivinhar a chave passa a custar 100 mil cálculos em vez de um.
Se só um lado ligar, nada é lido (erro de integridade).

Na `2.0 🚧` já vem ligado: `rkdPBKDF2` é o padrão, com o sal em `RALCriptoKeySalt`
(padrão `'ral-kdf'`; dê um próprio a cada instalação). As duas pontas precisam do
mesmo sal e da mesma derivação. Para usar a chave crua, `RALCriptoKeyDerivation :=
rkdNone` nas duas pontas, com uma chave do tamanho do AES.

## Como trafega (para quem implementa em outra linguagem)

Dois cabeçalhos próprios do RAL (a grafia "Encription" é a do protocolo; não
"corrija"):

| Cabeçalho | Significa | Valores |
|---|---|---|
| `Content-Encription` | como **este** corpo foi cifrado | `aes128cbc_pkcs7`, `aes192cbc_pkcs7`, `aes256cbc_pkcs7` |
| `Accept-Encription` | o que quem envia aceita receber | os mesmos, separados por vírgula |
| `Encription-Nonce` | `2.0 🚧`: a troca a que o corpo pertence; o cliente sorteia um por pedido, e a resposta usa o mesmo | segundos Unix, `.`, 32 dígitos hexadecimais |

Pedido:

```
POST /teste/dados HTTP/1.1
Content-Type: application/json
Content-Encoding: gzip
Content-Encription: aes128cbc_pkcs7
Accept-Encription: aes128cbc_pkcs7, aes192cbc_pkcs7, aes256cbc_pkcs7

<corpo comprimido e depois cifrado>
```

Com compressão, **primeiro comprime, depois cifra** (dado cifrado não comprime).

O corpo cifrado (desde a 1.1) é: **IV aleatório de 16 bytes** + texto cifrado (AES
CBC, PKCS#7) + **HMAC-SHA256 de 32 bytes** sobre IV + texto cifrado. A chave do HMAC
é `SHA-256(chave + 'ral-mac')`. O HMAC é conferido antes de decifrar: chave errada
ou corpo alterado dá erro, nunca lixo.

Na `2.0 🚧` a chave é a que o PBKDF2 derivou (quando ligado), e o HMAC cobre também a
troca: antes do IV entra um bloco com o tamanho em 4 bytes (big-endian) e o texto UTF-8
`aes256|ral-body/2|request|POST|<nonce>`; na resposta,
`aes256|ral-body/2|response|POST|<nonce>|200` (o status no fim). Um corpo não serve
em outra direção, outro método ou outro pedido. O servidor responde 400 a um nonce
fora de `ReplayWindow` (300 s) ou já visto (guarda até `ReplayCacheSize`, 1 000 000);
`ReplayWindow := 0` desliga essa conferência.

> [!WARNING]
> A 1.0 cifrava de outro jeito. Cliente 1.0 e servidor 1.1+ (ou o contrário) não se
> entendem: atualize os dois juntos. O mesmo vale entre um RAL anterior e a `2.0 🚧`
> com a cifra ligada.

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| `Encrypted data failed integrity check: wrong key or altered content.` | chave diferente, ou PBKDF2 ligado só de um lado | mesma chave e mesma configuração nos dois |
| o servidor recebe lixo | o servidor não tem a chave (na 2.0: falta o `TRALCriptoPlugin`) | configure o servidor |
| `Key must be provided.` | chave vazia | preencha `Key` |
| 415 ou 406 (`2.0 🚧`) | o cliente mandou o corpo em claro, ou sem `Accept-Encription` | a mesma `Key` no cliente, ou `TRALCriptoPlugin.Required := False` |
| `ecCryptAnswerPlain` no cliente (`2.0 🚧`) | a resposta veio em claro: o servidor sem a cifra, ou um proxy que a tirou | configure o servidor, ou `CriptoOptions.Required := False` |
| 400 com a cifra ligada (`2.0 🚧`) | o mesmo pedido cifrado mandado de novo, ou os relógios das pontas com mais de `ReplayWindow` segundos de diferença | acerte os relógios; uma repetição é recusada de propósito |

## Veja também
- [HTTPS](https)
- [Plugins](plugins)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `HashExample`: HMAC SHA-2 ([`Delphi/VCL/HashExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/HashExample) e [`Delphi/FMX/HashExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/FMX/HashExample) e [`Lazarus/LCL/HashExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/HashExample)).
- `CriptoExample`: AES e base64 ([`Delphi/VCL/CriptoExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/CriptoExample) e [`Delphi/FMX/CriptoExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/FMX/CriptoExample) e [`Lazarus/LCL/CriptoExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/CriptoExample)).
