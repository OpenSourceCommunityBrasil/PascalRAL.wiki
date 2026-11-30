[Home](home) \> [Servir site e arquivos](web-module) \> Sessões 🚧
# Sessões do navegador (TRALWebModule)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Nível: intermediário

**Em uma frase:** o `TRALWebModule` guarda dados por visitante; na 2.0 a sessão pode
ficar na memória, num armazém compartilhado entre servidores ou no próprio cookie.

**Você vai precisar:** `RALModuleWebPackage`; para `wssStore`, um `TRALKeyValueStore`
(como o `TRALFileStore` numa máquina, ou o `TRALRedisStore` do [Redis](redis) entre
máquinas).

## Onde a sessão fica

| `SessionStorage` | onde | quando usar |
|---|---|---|
| `wssMemory` (padrão) | no módulo; perdida ao reiniciar, um processo só | um servidor, precisa de objetos vivos |
| `wssStore` | em `SessionStore` | vários servidores/processos compartilhando |
| `wssCookie` | no navegador, assinada e cifrada com `SessionSecret` (AES-256 + HMAC) | sem estado no servidor |

```pascal
Web.SessionStorage := wssStore;
Web.SessionStore := TRALFileStore.Create(Self);   // pasta comum aos servidores

// ou, sem estado:
Web.SessionStorage := wssCookie;
Web.SessionSecret := 'segredo-longo-igual-em-todos-os-servidores';
```

## Usando

```pascal
procedure TForm1.Entrar(ARequest: TRALRequest; AResponse: TRALResponse);
var
  vSessao: TRALWebSession;
begin
  // ... confere a senha ...
  vSessao := Web.RegenerateSession(ARequest, AResponse);  // id novo no login
  vSessao.Values['usuario'] := 'ana';
  AResponse.Answer(HTTP_OK, '{"ok":true}');
end;

procedure TForm1.Sair(ARequest: TRALRequest; AResponse: TRALResponse);
begin
  Web.EndSession(ARequest, AResponse);
end;
```

| propriedade / método | |
|---|---|
| `SessionTimeout` | ms parada antes de cair (30 min); 0 = nunca |
| `MaxSessions` | máximo de sessões `wssMemory` guardadas ao mesmo tempo (100000; 0 = sem limite). Passado o limite, `OpenSession` para um navegador sem sessão levanta `ecWebSessionLimit` (6438), que uma rota do módulo responde 503 com `Retry-After`; nenhuma sessão viva é descartada. `wssStore` é limitado pelo armazém; `wssCookie` não guarda nada no servidor |
| `SessionStore`, `SessionSecret` | exigidos por `wssStore` e `wssCookie` |
| `SessionCookieMaxSize` | maior cookie de sessão em bytes (4000); um valor que passe disso levanta exceção |
| `OpenSession` | acha ou cria a sessão e envia o cookie |
| `Session[ARequest]` | só procura; `nil` se não houver |
| `RegenerateSession` | novo id mantendo o conteúdo: chame no **login**, contra fixação de sessão |
| `EndSession` | apaga a sessão e manda o navegador largar o cookie (**logout**) |
| `TRALWebSession.Name` | o id |
| `Values[nome]` | texto, em qualquer armazenamento |
| `Objects[nome]` | objeto vivo, **só** em `wssMemory` |
| `HasValue`, `DeleteValue`, `ValueNames`, `Clear` | o resto da lista |

## Por que objetos vivos só na memória

Em `wssStore` e `wssCookie` a sessão existe só durante um pedido: é lida do armazém
ou do cookie e liberada no fim. Um objeto não sobreviveria a isso (nem poderia ser
gravado), então `Objects` levanta exceção fora de `wssMemory`. Guarde **texto** em
`Values` (um id, um JSON) e recrie o objeto quando precisar.

## Armadilhas

| o que acontece | causa | o que fazer |
|---|---|---|
| sessão por cookie não some no logout em outro aparelho | o servidor não guarda nada: uma cópia do cookie vale até `SessionTimeout` | use `wssStore` se precisa revogar |
| exceção ao gravar em `Session[ARequest]` | no modo cookie ela é só leitura | use `OpenSession` para alterar |
| 503 em `OpenSession` sob carga de visitantes sem cookie | `MaxSessions` atingido | abra a sessão só onde ela é preciso (login, carrinho), não em toda página; aumente o limite se a memória deixa |
| valor não chega ao navegador | gravado depois do primeiro `Send` de uma resposta em fluxo | grave antes do primeiro `Send` |
| todos deslogados ao trocar de servidor | `SessionSecret` diferente ou vazio | mesmo segredo em todos; trocar encerra todas as sessões |
| exceção ao iniciar | `wssStore` sem `SessionStore`, `wssCookie` sem `SessionSecret` | preencha |
| cookie estoura 4 KB | muito dado em `Values` | guarde só ids; ou use `wssStore` |

O cookie vai `HttpOnly`, `SameSite=Lax` e `Secure` sob HTTPS.

## Veja também

- [Servir site e arquivos](web-module) · [Proteção CSRF](csrf) · [Autenticação](autenticacao)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `WebSessionExample`: sessão web (store ou cookie) ([`Delphi/Console/WebSessionExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/WebSessionExample) e [`Lazarus/Console/WebSessionExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/WebSessionExample)).
- `FileStoreExample`: chave-valor em arquivo entre processos ([`Delphi/Console/FileStoreExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/FileStoreExample) e [`Lazarus/Console/FileStoreExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/FileStoreExample)).
