[Home](home) \> [Objetos no corpo](objetos) \> Controllers por atributos 🚧
# Controllers por atributos e cliente por interface

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · **Delphi 2010 em diante** (atributos e RTTI estendida; o cliente por
> interface pede XE2+) · Nível: intermediário

**Em uma frase:** escreva uma classe com métodos marcados (`[GET('/{id}')]`, `[POST]`) e
o `TRALControllerModule` cria as rotas; descreva a mesma API numa interface e o
`TRALRestProxy` vira o cliente. Para quem vem do DMVC, MARS ou WiRL.

**Você vai precisar:** os pacotes `RALModuleObjectsPackage` e
`RALModuleControllersPackage`. No Lazarus/FPC 3.2 o pacote compila vazio: use as
[rotas de objeto](objetos), que fazem o mesmo de forma RAD.

## O controller

```pascal
uses RALControllers, RALObjectRTTI;

type
  [Path('/produtos')]
  TProdutoController = class(TRALObject)
  public
    [GET]
    function Listar([FromQuery('nome')] AFiltro: string): TObjectList<TProduto>;
    [GET('/{id}')]
    function Obter(id: Integer): TProduto;
    [POST, Roles('admin')]
    function Criar(AProduto: TProduto; AResponse: TRALResponse): TProduto;
    [DELETE('/{id}')]
    procedure Apagar(id: Integer);
    [GET('/soma'), Produces('text/plain')]
    function Soma(a, b: Integer): string;
  end;

Modulo := TRALControllerModule.Create(Self);
Modulo.RegisterController(TProdutoController);
Modulo.Server := Servidor;
```

Ou, no Object Inspector, `Controllers` do módulo com o nome da classe registrada por
`RALRegisterController(TProdutoController)`.

### De onde vem cada parâmetro

| parâmetro | vem de |
|---|---|
| `[FromPath]` | só o caminho (o `{id}` da rota); um nome que o caminho não tem fica vazio |
| `[FromQuery('nome')]` | só a query string; um array (`TArray<Integer>`, `TArray<string>`) recebe todos os valores do nome (`?id=1&id=2` → `[1, 2]`, vazio sem o nome; um valor que não converte é 400) |
| um tipo simples sem atributo | o caminho ou a query string, depois um campo de formulário; **nunca** um cabeçalho ou cookie do mesmo nome (use `[FromHeader]`/`[FromCookie]`) |
| `[FromHeader('X-Tenant')]` | o cabeçalho |
| `[FromCookie('sessao')]` | o cookie que o pedido trouxe |
| `[FromBody]` ou uma classe, record ou array | o corpo (validado: 422) |
| `TRALRequest`, `TRALResponse` | o pedido e a resposta |

`[FromQuery]` lê só a query: um parâmetro que vem de um campo de formulário fica sem
atributo. O `TRALRestProxy` manda um argumento `[FromCookie]` como cookie.

Um texto que não converte (`/produtos/abc` para um `Integer`), um nome que o enum não
tem (`?status=xyz`) ou um número fora da faixa do tipo (`300` num `Byte`) é **400**, com
o nome do parâmetro na mensagem; o método nunca recebe um valor que o tipo não tem.

### O que o método devolve

Um objeto sai no formato do `Accept` e é liberado depois da resposta, **exceto** quando é
de outro dono: o pedido, a resposta, o próprio controller, o objeto do corpo que o método
recebeu (`Result := AItem`), o valor de um campo de objeto do controller (que o controller
libera no destrutor), um componente com `Owner`, ou quando o método tem `[KeepResult]`.
O RAL não reconhece sozinho um item de uma lista do controller (`Result := FItens[0]`),
um filho do corpo ou um cache: esses pedem `[KeepResult]`. Record, array, número, booleano saem em JSON; `string` com
`[Produces('text/plain')]` sai como texto; `procedure` responde **204**, a não ser que
tenha respondido pelo parâmetro `TRALResponse` (o `AResponse.Answer(...)` dela fica) ou
feito streaming. O status padrão é 200; mude em `AResponse.StatusCode`. Uma exceção segue
o `ExceptionMap` do servidor (por exemplo, `ENaoEncontrado` → 404).

```pascal
[GET('/padrao'), KeepResult]
function Padrao: TConfig;    // devolve um objeto global: o RAL não o libera
```

O controller é criado a cada pedido e liberado depois. `[Roles('admin')]` vira o `Roles`
da rota ([papéis e políticas](autorizacao)); `[AllowAnonymous]` dispensa autenticação.
Entre `/produtos/soma` e `/produtos/{id}`, o caminho literal é registrado primeiro e
ganha.

Métodos sobrecarregados (`overload`) com atributos de verbo viram uma rota cada um, e
cada rota chama o seu overload.

## O cliente por interface

```pascal
uses RALControllers, RALRestProxy;

type
  IProdutos = interface(IInvokable)
    ['{6B0F1E1A-7C38-4C55-9C3C-2B1E5A0C9D11}']
    [GET('/produtos/{id}')]
    function Obter(id: Integer): TProduto;
    [POST('/produtos')]
    function Criar(AProduto: TProduto): TProduto;
    [GET('/produtos')]
    function Listar([FromQuery('nome')] AFiltro: string): TArray<TProduto>;
  end;

Api := TRALRestProxy.Make<IProdutos>(Cliente);   // Cliente: um TRALClient
Produto := Api.Obter(1);                         // você libera o objeto
```

Uma resposta 400 ou maior (ou nenhuma) levanta `ERALRestProxy` com `Status` e `Body`.

## Erros comuns

| sintoma | causa |
|---|---|
| nenhuma rota criada | método sem atributo de verbo, ou declarado na seção `private` (precisa de RTTI: `public`/`published`) |
| "has no GUID" | a interface precisa de `['{...}']` e herdar de `IInvokable` |
| parâmetro sempre vazio | o nome do parâmetro não é o da query: use `[FromQuery('nome')]`; ou o valor vem de cabeçalho ou cookie: use `[FromHeader]`/`[FromCookie]` |

## Veja também

- [Objetos no corpo](objetos)
- [Validação](validacao)
- [Papéis e políticas](autorizacao)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `RestProxyExample`: chamar uma API por uma interface ([`Delphi/Console/RestProxyExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/RestProxyExample)).
- `ControllersExample`: um CRUD escrito como controller ([`Delphi/Console/ControllersExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ControllersExample)).
