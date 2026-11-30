[Home](home) \> Motor XSocket 🚧
# Motor XSocket (Delphi-Cross-Socket)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · só Delphi 11 ou mais novo, Windows e Linux · Nível: intermediário

**Em uma frase:** servidor e cliente HTTP/1.1 assíncronos sobre a biblioteca
[Delphi-Cross-Socket](https://github.com/winddriver/Delphi-Cross-Socket) (IOCP no Windows, epoll no Linux),
com HTTPS pelo OpenSSL dela.

**Você vai precisar:** o pacote `XSocketRAL`, o código-fonte da Delphi-Cross-Socket no caminho de
bibliotecas do Delphi (as pastas `Net`, `Utils` e `DelphiToFPC`), as units de criptografia do
[CnPack](https://github.com/cnpack/cnvcl) (as pastas `Source/Crypto` e `Source/Common`, que a
biblioteca usa desde outubro de 2026) e, para HTTPS, o OpenSSL 3. O instalador do RAL configura as
duas bibliotecas.

> [!NOTE]
> A biblioteca **não compila no Delphi 10.4 nem em versões abaixo do 11**, e não existe para o
> Lazarus. Use uma cópia limpa dela: edições soltas na sua cópia de trabalho quebram a compilação.

## Servidor: `TRALXSocketServer`

```pascal
uses RALXSocketServer;

Servidor := TRALXSocketServer.Create(Self);
Servidor.Port := 8080;
Servidor.CreateRoute('ping', Tratador.Ping);
Servidor.Active := True;
```

HTTPS, com o certificado em arquivos PEM (ou em texto PEM, em `CertPEM` e `KeyPEM`):

```pascal
Servidor.SSL.CertFile := 'cert.pem';
Servidor.SSL.KeyFile := 'key.pem';             // sem senha: a biblioteca não aceita chave protegida
Servidor.SSL.Enabled := True;
```

| propriedade | padrão | |
|---|---|---|
| `IoThreads` | 0 | threads de entrada e saída da biblioteca; 0 = duas por processador, mais uma |
| `ExecuteInIOThread` | falso | executa o pedido na própria thread de E/S, sem passar a um trabalhador |
| `PoolCount` | 0 | threads trabalhadoras que executam os pedidos; 0 = quatro por processador; sem efeito com `ExecuteInIOThread` |
| `SSL` | desligado | `CertFile`/`KeyFile` ou `CertPEM`/`KeyPEM`; sem senha de chave |

**`ExecuteInIOThread`** é um pouco mais rápido para tratadores curtos, mas um tratador que bloqueia
(banco, chamada a outro servidor) ou que faz fluxo **segura a thread de E/S**, e toda conexão
dela espera. Deixe falso se há rotas lentas.

O motor também entrega [resposta em fluxo](resposta-em-fluxo) ao vivo (em pedaços, com
`Transfer-Encoding: chunked`).

## Cliente: `EngineType := 'XSocket'`

```pascal
uses RALXSocketClient;

Cliente.EngineType := 'XSocket';
Cliente.BaseURL.Text := 'http://servidor:8080';
```

- Mantém a conexão aberta entre as chamadas (keep-alive).
- Entrega o corpo como veio e o RAL o descomprime, como nos outros motores (dentro do
  `MaxResponseSize` e do `RALMaxDecompressedSize`); cookies, cabeçalhos e
  `RequestTimeout` funcionam igual. Numa Delphi-Cross-Socket anterior a 20/10/2026 (sem
  `PreserveResponseEntity`) a própria biblioteca descomprime `gzip`/`deflate`, fora do
  limite.
- **Não confere o certificado do servidor** e não tem pin: com `SSL.Verify := svAlways` a chamada
  é **recusada** (`rteCertificate`), em vez de aceitar sem conferir. Com `svNever` conecta.
- **Não segue redirecionamentos.**
- **Não entrega a resposta em fluxo:** o corpo chega inteiro e os eventos de fluxo recebem tudo no fim.

## Limites

- `HEAD` fecha a conexão depois da resposta.
- Uma resposta com status `>= 400` também fecha a conexão.
- Respostas ao vivo (fluxo) simultâneas: no máximo `IoThreads - 1`; as demais são respondidas inteiras.
- Só HTTP/1.1: sem HTTP/2 e sem `Upgrade`.
- O `MaxPostDataSize` da biblioteca é o limite do corpo do RAL (`RALRequestBodyLimit`: o
  `MaxRequestSize` do `TRALLimitsPlugin`, senão `RALMaxRequestBody`, 1 GB por padrão),
  sobre os bytes que chegaram. O corpo fica como veio (a política de corpo da biblioteca,
  desde 20/10/2026): o RAL descomprime `gzip`/`deflate` dentro do `RALMaxDecompressedSize`
  e desmonta formulário e multipart, como nos outros motores. Numa biblioteca mais antiga
  ela mesma faz isso, fora do limite. Compilado no Win32, Win64 e Linux64 e medido contra a
  biblioteca (um gzip que infla a 10 MB com teto de 1 MB é respondido como no Indy); a
  biblioteca pede as unidades `CnMD5`, `CnSHA1` e `CnSHA2` do CnPack no caminho.

## Quando usar

| Você quer | Use |
|---|---|
| muitas conexões abertas no Delphi 11+, sem uma thread por conexão | este motor |
| servidor assíncrono sem depender do mORMot2 | este motor |
| máxima vazão de pedidos curtos | o mORMot2 com `smAsync` rende bem mais ([Qual motor escolher?](qual-motor)) |
| cliente que confere o certificado ou segue redirecionamento | outro motor (Indy, netHTTP, mORMot2) |
| Delphi 10.4 ou anterior, ou Lazarus | outro motor |

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| não compila (`Net.CrossSocket.Base` não encontrada) | a biblioteca não está no caminho do Delphi | adicione as pastas `Net`, `Utils` e `DelphiToFPC` |
| não compila (`CnMD5` não encontrada) | falta o CnPack, que a Delphi-Cross-Socket usa desde 10/2026 | adicione `Source/Crypto` e `Source/Common` do CnPack ao caminho |
| não compila no 10.4 | a biblioteca pede o Delphi 11 | use outro motor |
| HTTPS não sobe | falta o OpenSSL 3, ou `CertFile`/`KeyFile` errados, ou chave com senha | confira as DLLs/`.so`, os caminhos e gere a chave sem senha |
| cliente recusa o certificado com `svAlways` | o motor não confere certificado | use `svNever` em teste, ou outro motor |
| tudo trava com `ExecuteInIOThread` | tratador lento segura a thread de E/S | desligue a opção |

## Veja também

- [Qual motor escolher?](qual-motor), [Resposta em fluxo](resposta-em-fluxo).
- Exemplo: `Delphi/Console/XSocketExample` no repositório PascalRAL-Samples.
