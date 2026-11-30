[Home](home) \> O cliente
# O cliente (TRALClient)

> Vale para a 1.1 em diante · Delphi e Lazarus · Nível: iniciante

**Em uma frase:** o `TRALClient` faz pedidos a qualquer servidor HTTP (RAL ou
não), com o mesmo código para todos os motores.

**Você vai precisar:** o [primeiro cliente](quick-examples) funcionando.

## O básico

```pascal
Cliente.EngineType := 'Indy';                 // e a unit RALIndyClient no uses
Cliente.BaseURL.Text := 'https://api.empresa.com.br';
```

| Motor (`EngineType`) | Unit no `uses` | Onde |
|---|---|---|
| `'Indy'` | `RALIndyClient` | Delphi e Lazarus |
| `'mORMot2'` | `RALSynopseClient` | Delphi e Lazarus |
| `'netHTTP'` | `RALnetHTTPClient` | Delphi; no Windows não precisa de DLL nenhuma |
| `'fpHTTP'` | `RALfpHTTPClient` | Lazarus |
| `'OkHttp'` `1.2` | `RALOkHttpClient` | Delphi, Android |
| `'MsQuic'`, `'Kwik'` `1.2` | `RALMsQuicClient`, `RALKwikClient` | só com servidor RAL MsQuic ([QUIC](quic)) |

## Enviar dados

Preencha `Cliente.Request` e chame o método:

```pascal
Cliente.Request.Clear;                                   // limpa o pedido anterior
Cliente.Request.AddQuery('cidade', 'Recife');            // ?cidade=Recife
Cliente.Request.AddHeader('X-Empresa', '12');            // cabeçalho
Cliente.Request.AddCookie('sessao', 'abc');              // cookie
Cliente.Request.AddBody('{"nome":"Ana"}', rctAPPLICATIONJSON); // corpo JSON
// ou campos de formulário:      Cliente.Request.AddField('nome', 'Ana');
// ou um arquivo (multipart):    Cliente.Request.AddFile('C:\foto.jpg');
Cliente.Post('/clientes', Resposta);
```

Métodos: `Get`, `Post`, `Put`, `Patch`, `Delete`.

Os cookies que o servidor manda (`Set-Cookie`, como o de um login) o cliente guarda e
devolve sozinho nos próximos pedidos, como um navegador. Cada `TRALClient` tem os
seus, também com vários pedidos em paralelo; dois clientes nunca dividem cookies
(`1.2`).

Quem guarda os cookies depende do motor. Indy e netHTTP usam o jar da própria
biblioteca; fpHTTP, InProc, mORMot2 (Synopse), NgHttp2 e os demais, que não têm jar,
usam o do RAL, `TRALCookieJar`, em `Cliente.Cookies` (unit `RALCookieJar`, no pacote
`PascalRAL`; para esses motores o jar da biblioteca fica vazio e o do RAL é que vale).
Ele segue as regras da RFC 6265: o cookie sem `Domain` vale só para aquele host; com
`Domain` vale também para os subdomínios (um `Domain` que o host não cobre, ou que é um
nome só como `com`, é recusado); `Path` (ou o caminho padrão da URL) limita onde o cookie
vai; `Secure` só segue por https (e para `localhost` e `inproc://`); `Max-Age` vence
`Expires`, e `Max-Age=0` ou uma data passada apaga o cookie; `HttpOnly` e `SameSite` ficam
guardados. Sem lista de sufixos públicos. Cada domínio guarda até 50 cookies e o jar
3000 (`MaxPerDomain`, `MaxTotal`): passado disso sai o mais antigo.

```pascal
Cliente.Get('/login', Resposta);        // o Set-Cookie da resposta entra no jar
Cliente.Get('/perfil', Resposta);       // o Cookie vai sozinho
Cliente.Cookies.Count;                  // quantos há
Cliente.Cookies.Info(0, Cookie);        // nome, valor, domínio, caminho, validade...
Cliente.Cookies.Store('http://servidor/', 'tema=escuro; Path=/');   // pôr um à mão
Cliente.Cookies.Clear;                  // esquecer todos (logout local)
```

Um cookie que você põe no `Request` (`AddCookie`) vence o do jar de mesmo nome naquele
pedido e não entra no jar. Num redirecionamento que o fpHTTP segue, o `Set-Cookie` do 3xx
entra no jar e o salto seguinte já leva os cookies que casam com ele; o mORMot2 segue o
redirecionamento por dentro da biblioteca e mantém o cabeçalho `Cookie` do primeiro
pedido (o `Set-Cookie` do 3xx entra no jar para os próximos pedidos). Com `KeepCookies`
desligado nenhum dos jars é usado.

## Duas formas de chamar

**Esperar a resposta** (o programa para até ela chegar):

```pascal
Cliente.Get('/clientes/7', Resposta);
try
  if Resposta.StatusCode = HTTP_OK then
    Memo1.Text := Resposta.ResponseText;
finally
  Resposta.Free;            // nessa forma a resposta é sua
end;
```

Falha de rede (servidor fora, tempo esgotado) **levanta exceção**: use `try/except`.

**Com evento** (a resposta chega num procedimento seu):

```pascal
Cliente.Get('/clientes/7', AoResponder, ebMultiThread);

procedure TForm1.AoResponder(ASender: TObject; AResponse: TRALResponse;
  AException: StringRAL);
begin
  if AException <> '' then
    ShowMessage('Falhou: ' + AException)
  else
    Memo1.Text := AResponse.ResponseText;   // não guarde AResponse: é liberada depois
end;
```

| Terceiro parâmetro | O que acontece |
|---|---|
| `ebSingleThread` | o evento roda **antes** de `Get` voltar. É o padrão desde a `1.2` (antes era o outro) |
| `ebMultiThread` | `Get` volta na hora; o evento roda depois, na thread principal. **Use em botões**, para a tela não travar |

## Vários servidores: troca automática

Uma URL por linha em `BaseURL`. Se o primeiro não responde, o cliente tenta o
próximo:

```pascal
Cliente.BaseURL.Text := 'https://servidor1:8000'#13'https://servidor2:8000';
```

Só repete em outro servidor quando é seguro: falha de conexão (com qualquer método)
ou tempo esgotado em GET, PUT, DELETE. Um POST que já foi enviado **não** é
repetido, para não gravar duas vezes.

Na 2.0 🚧, `Retry` repete no mesmo servidor depois de um 503 ou 429, com espera
crescente, e `CircuitBreaker` para de chamar um servidor que só falha: ver
[Operação](operacao#no-cliente-repetir-e-desistir-retry-circuitbreaker).

## Propriedades úteis

| Propriedade | Padrão | O que faz |
|---|---|---|
| `ConnectTimeout` | 30000 | ms para conectar |
| `RequestTimeout` | 10000 | ms esperando a resposta |
| `Authentication` | vazio | login ([Autenticação](autenticacao)) |
| `CompressType` | `ctGZip` | comprime o que envia. Só vale com `RALCompressZLib` (gzip, deflate, zlib) no `uses`; sem a unit, vai sem compressão |
| `CriptoOptions` | desligado | cifra o corpo, entre RAL e RAL ([Criptografia](criptografia-externa)) |
| `AcceptEncoding` | vazio (`1.2`) | o que o cliente aceita receber comprimido: vazio oferece tudo o que está no `uses`, `'identity'` pede sem compressão. Um `Accept-Encoding` posto em `Request` vence |
| `SkipCompressedTypes` | ligado (`2.0 🚧`) | não comprime o que já vem comprimido (imagem, zip, pdf) ([Corpo sem cópias](corpo-unico)) |
| `SpoolAbove` | 0 (`2.0 🚧`) | bytes acima dos quais a resposta é recebida em arquivo temporário |
| `MaxResponseSize` | 1 GB (`2.0 🚧`) | teto do corpo da resposta como chega (antes de descomprimir); passado dele a chamada falha (`rteOther`, erro 6408); 0 = sem teto. Indy, fpHTTP, netHTTP, mORMot2 lendo aos pedaços, NgHttp2 e MsQuic param de ler ali; OkHttp, Kwik, XSocket, InProc e o mORMot2 lendo inteiro conferem quando o corpo chegou. Os pedaços entregues a `OnReceiveData` sem `KeepStreamBody` não contam |
| `KeepAlive` | ligado | mantém a conexão aberta entre pedidos |
| `PoolConnection.Enabled` | ligado (`1.2`) | reaproveita a conexão do mesmo servidor |
| `PoolConnection.MaxIdle` | 32 (`1.2`) | quantos motores (e conexões) ficam guardados parados |
| `PoolConnection.IdleTimeout` | 300000 (`1.2`) | ms que um motor parado é guardado; 0 guarda para sempre |
| `ShareConnection` | ligado (`1.2`) | clientes iguais dividem uma conexão (NetHTTP, OkHttp, QUIC) |
| `HTTPVersion` | `rhvDefault` | `rhv2` pede HTTP/2 ([HTTP/2](http2)) |
| `KeepAliveInterval` | 0 (`1.2`) | ms entre testes de uma conexão HTTP/2 parada ([HTTP/2](http2)) |
| `MaxRedirects` | 3 | quantos redirecionamentos seguir; 0 não segue nenhum (o 3xx é a resposta) |
| `KeepCookies` | ligado (2.0 🚧) | guarda os cookies que o servidor manda e os devolve (jar da biblioteca no Indy e no netHTTP, `Cookies` nos outros motores); desligue num cliente que chama em nome de vários usuários, como um proxy |
| `SSL` | o do motor | qual certificado aceitar ([HTTPS no cliente](https-cliente-ral)) |
| `UserAgent` | `RALClient <versão>` | como o cliente se identifica |

## Eventos

| Evento | Quando |
|---|---|
| `OnResponse` | a resposta de uma chamada com evento, quando não foi passado nenhum |
| `OnBeforeExecute` | antes de cada tentativa (1.1): acrescentar cabeçalho, cancelar sem rede |
| `OnAfterExecute` | depois de cada tentativa (1.1): log, tempo gasto |
| `OnValidateServerCert` | decidir se aceita o certificado do servidor |

`OnBeforeExecute` e `OnAfterExecute` são por **tentativa**, não por chamada: a troca
para o próximo `BaseURL` e a repetição depois de um 401 são tentativas novas, com
`AInfo.Attempt` maior. Quem quer contar chamadas ignora `Attempt > 1`. Os dois rodam
na thread do pedido, sem `Synchronize`: com `ebMultiThread`, não é a thread
principal.

## Threads e conexões `1.2`

- **Cada thread tem o seu `Request`.** Preencher numa thread e chamar em outra
  funciona: a primeira vez que outra thread lê `Request`, ela recebe uma cópia do que
  a thread que criou o cliente preencheu. Termine de preencher antes de iniciar a
  thread que vai chamar.
- **`PoolConnection` e `ShareConnection` não são a mesma coisa**, e os dois ligados
  convivem. O pool guarda os motores (e a conexão de cada um) entre pedidos, e é o que
  vale para Indy, mORMot2 e fpHTTP. O `ShareConnection` faz clientes diferentes
  dividirem a conexão, nos motores que sabem (netHTTP, OkHttp, QUIC).
- **Objeto que passa um método seu como evento e pode morrer antes da resposta**
  chama `Cliente.DropCallbacks(Self)` no destrutor. Os datasets do DBWare já fazem.
- **Liberar o cliente com pedidos em andamento** (2.0 🚧) cancela esses pedidos: um
  fluxo SSE para no próximo pedaço, e não há nova tentativa nem outra `BaseURL`. O
  `Free` espera as threads deles terminarem, sem prazo, então pode demorar até a
  tentativa em curso acabar (a resposta que já vinha chegando, ou o tempo limite dela).
  Nenhuma thread fica lendo um cliente liberado. `WaitPendingRequests` espera do mesmo
  jeito, sem liberar.

## Saber por que falhou

`Resposta.TransportError` (na forma com evento) diz o tipo de falha, sem comparar
texto:

| Valor | Significa |
|---|---|
| `rteNone` | chegou uma resposta HTTP (até um 404 ou 500) |
| `rteConnect` | não conectou (servidor fora, DNS, firewall) |
| `rteTimeout` | conectou, mas não respondeu a tempo |
| `rteCertificate` | o certificado do servidor foi recusado |
| `rteCancelled` | `OnBeforeExecute` cancelou |
| `rteCircuitOpen` | o `CircuitBreaker` está aberto: nada saiu (2.0 🚧) |

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| `Engine X not found` | a unit do motor não está no `uses` | acrescente-a |
| a tela trava durante o pedido | chamada sem `ebMultiThread` | passe `ebMultiThread` |
| Access violation depois do pedido | `Resposta` não foi liberada, ou foi liberada duas vezes, ou guardada do evento | na forma "esperar", `Free` uma vez; no evento, não guarde |
| o servidor recebe o corpo vazio | parâmetro criado com `AddValue` sem tipo | use `AddBody`/`AddField` |
| o corpo chega comprimido/ilegível | o servidor comprimiu num formato que o cliente não tem | `RALCompressZLib` no `uses` |

## Veja também
- [Cliente SOAP](cliente-soap) `2.0 🚧`: um `TRALClient` que chama serviços SOAP
  pelo WSDL; para REST, o `TRALClient` continua o mesmo
- [HTTPS no cliente](https-cliente-ral)
- [HTTP/2](http2)
- [Android](android)
