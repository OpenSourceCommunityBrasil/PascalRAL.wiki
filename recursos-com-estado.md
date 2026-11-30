[Home](home) \> Recursos com estado 🚧
# Recursos com estado (uma instância por sessão)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** com o `TRALStatefulModule` você escreve as rotas como métodos de uma
classe e guarda o estado do usuário (o carrinho, o passo de um assistente) em campos
comuns: cada sessão tem a sua instância, e as chamadas a uma instância nunca rodam ao
mesmo tempo, então não há trava para escrever.

**Você vai precisar:** o pacote `RALModuleStatefulPackage` (só requer `PascalRAL`).

## A classe do recurso

```pascal
uses RALStatefulModule;

type
  TCarrinho = class(TRALStatefulResource)
  private
    FItens: TStringList;
    procedure Adicionar(ARequest: TRALRequest; AResponse: TRALResponse);
    procedure Ver(ARequest: TRALRequest; AResponse: TRALResponse);
  protected
    procedure DefineRoutes; override;
  public
    constructor Create(AOwner: TComponent); override;
    destructor Destroy; override;
  end;

procedure TCarrinho.DefineRoutes;
begin
  Route('carrinho/adicionar', Adicionar);
  Route('carrinho', Ver);
end;

procedure TCarrinho.Adicionar(ARequest: TRALRequest; AResponse: TRALResponse);
begin
  StartSession;                                        // guarda esta instância como a sessão do usuário
  FItens.Add(ARequest.ParamByName('item').AsString);   // campo comum, sem trava
  AResponse.Answer(200, IntToStr(FItens.Count) + ' itens', rctTEXTPLAIN);
end;

initialization
  RALRegisterResource(TCarrinho);
```

## O módulo

```pascal
  FCarrinhos := TRALStatefulModule.Create(Self);
  FCarrinhos.ResourceClass := 'TCarrinho';
  FCarrinhos.Lifetime := mlPerSession;
  FCarrinhos.Server := FServidor;
```

| `Lifetime` | quanto vive a instância |
|---|---|
| `mlShared` | uma só, para todos os pedidos, criada quando o servidor sobe |
| `mlPerSession` (padrão) | uma por sessão de usuário, liberada `SessionTimeout` segundos (padrão 1200) depois do último pedido dela. Um pedido sem sessão roda numa instância só dele, liberada no fim, a não ser que o handler chame `StartSession` |
| `mlPerRequest` | uma nova a cada pedido, liberada no fim dele |

- A sessão é um cookie próprio (`CookieName`, padrão `ralres`; `HttpOnly`,
  `SameSite=Lax`, `Secure` com HTTPS). Ela só nasce quando um handler chama
  `StartSession` (antes do primeiro `Send` de uma resposta em fluxo): é ele que guarda
  a instância, dá o `SessionId` e manda o cookie. Um pedido sem cookie, ou com um
  desconhecido ou vencido, que não chama `StartSession` não deixa nada para trás - quem
  só lê (uma vitrine, um robô) não custa sessão.
- `MaxSessions` (padrão 10000; 0 = sem limite) limita as sessões vivas. No limite,
  `StartSession` responde `False` e a instância vale só para aquele pedido: nenhuma
  sessão viva é descartada para dar lugar a outra.
- Parar o servidor com uma chamada em andamento não libera a instância debaixo dela:
  a chamada termina, a instância sai quando ela acaba, e um pedido que chega enquanto o
  servidor para recebe 503. As rotas do recurso são refeitas ao religar.
- `OnCreateResource` e `OnFreeResource` avisam quando uma instância nasce e quando vai ser
  liberada (para gravar o carrinho num banco, por exemplo).
- Pedidos da mesma sessão ao mesmo tempo (duas abas) esperam um pelo outro; sessões
  diferentes rodam em paralelo.

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "não está registrada (RALRegisterResource)" | falta registrar a classe | `RALRegisterResource` na `initialization` |
| o carrinho some a cada pedido | o cliente não devolve o cookie | confira o cliente (um navegador devolve; num programa, guarde e mande o cookie) |
| estado some depois de um tempo parado | `SessionTimeout` | aumente, ou grave no `OnFreeResource` |
| o carrinho não guarda nada entre os pedidos | o handler não chamou `StartSession` (2.0) | chame `StartSession` no handler que grava o estado |

## Vindo de uma 2.0 anterior

Um recurso `mlPerSession` que guardava estado desde o primeiro pedido precisa chamar
`StartSession` no handler que grava. Antes, toda requisição sem cookie criava uma
sessão, e no `MaxSessions` a sessão parada havia mais tempo era descartada.

## Veja também

- [Sessões](sessoes), [Serviços (contêiner)](servicos)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `StatefulExample`: recursos com estado ([`Delphi/Console/StatefulExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/StatefulExample) e [`Lazarus/Console/StatefulExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/StatefulExample)).
