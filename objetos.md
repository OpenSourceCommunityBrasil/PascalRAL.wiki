[Home](home) \> [Servidor](rotas) \> Objetos no corpo 🚧
# Receber e devolver objetos (JSON, formulário, CSV, YAML)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** em vez de ler params um a um, a rota recebe o corpo já convertido num
objeto seu, validado, e responde com um objeto no formato que o cliente pediu
(`Accept`).

**Você vai precisar:** o pacote `RALModuleObjectsPackage`.

## A classe

Qualquer classe com propriedades `published`. Descenda de `TRALObject` (um `TPersistent`
com construtor virtual) para o RAL chamar o seu `Create` e criar o que a classe possui:

```pascal
type
  TItem = class(TCollectionItem)
  published
    property Produto: string ...;
    property Qtd: Integer ...;
  end;

  TPedido = class(TRALObject)
  public
    constructor Create; override;     // cria FItens e FEndereco
    destructor Destroy; override;
  published
    property Id: Int64 ...;
    property Cliente: string ...;
    property Criado: TDateTime ...;   // ISO 8601
    property Cores: TCores ...;       // conjunto -> ["azul","verde"]
    property Endereco: TEndereco read FEndereco;   // objeto aninhado
    property Itens: TCollection read FItens;       // array
    property Obs: TStrings read FObs;              // array de textos
  end;

initialization
  RALRegisterObjectClass(TPedido);   // para achar a classe pelo nome
```

Também viram JSON: `TStream` (base64), `TDataSet` (array de registros) e listas
`TObjectList` registradas com `RALRegisterListClass(TMinhaLista, TItem)`. Com RTTI
estendida (Delphi 2010+), `TObjectList<T>`, records e arrays também
(`TRALObjectRTTI.ToText<T>` / `FromText<T>`).

## A rota

```pascal
Server.CreateObjectRoute('pedidos', 'TPedido', Salvar).Allow([amPOST]);

procedure TForm1.Salvar(ARequest: TRALRequest; AResponse: TRALResponse; ABody: TObject);
var
  vPedido: TPedido;
begin
  vPedido := TPedido(ABody);           // lido, validado; o RAL libera depois
  ...
  RALAnswerObject(ARequest, AResponse, HTTP_Created, vPedido);
end;
```

No Object Inspector: `BodyClass` e o evento `OnReplyObject` da rota. Corpo ilegível
(JSON quebrado) é **400**; tipo que nenhum formatador lê é **415**; regra quebrada é
**422** ([validação](validacao)), sempre em `application/problem+json`.

Um valor que não cabe no tipo da propriedade também é **400**, com o nome do campo na
mensagem, e nada é gravado nela: `1.5` ou `{}` num `Integer`, `4294967297` num `Integer`,
`300` num `Byte`, um número fora do `Int64`, um ordinal ou um nome que o enum não tem.
Um número sem fração vale (`1e3` é 1000, `"12"` é 12), e um `Cardinal` acima de
2.147.483.647 é lido e escrito inteiro. Antes, o valor errado virava -1 (que costuma
querer dizer "sem limite") ou era cortado no tamanho do tipo, sem erro.

Se o **setter** da propriedade levanta uma exceção, o cliente recebe o 400 com o texto
que a regra do servidor deixa (`ErrorText`): com `HideErrorDetails` ligado (o padrão),
só o texto genérico, nunca a mensagem da exceção (que pode trazer nome de tabela, SQL,
caminho); desligado, a mensagem, sem o nome da classe. Para dar ao cliente um texto seu,
levante `ERALObjectJSON`.

Sem rota de objeto, as mesmas peças avulsas: `RALReadBody(ARequest, Obj)`,
`RALReadParams(ARequest, Obj)` (query, path, cabeçalho e campos pelo nome da
propriedade; o parâmetro que a rota tirou do caminho vem antes de um cabeçalho ou cookie
de mesmo nome, e depois vale o primeiro de cada nome) e `RALAnswerObject`.

## Formatos (negociação)

| tipo | lê | escreve |
|---|---|---|
| `application/json` (e `*+json`) | sim | sim (padrão) |
| `application/x-www-form-urlencoded`, `multipart/form-data` | sim | urlencoded |
| `text/csv` | uma coleção | coleção, lista, dataset |
| `application/yaml` | não | sim |

Num formulário, um campo que vem mais de uma vez (`tags=a&tags=b`, como manda um
checkbox múltiplo ou um `select multiple`) vai inteiro para uma propriedade de lista
(`TStrings`, `TCollection`, `TList` registrada ou conjunto), tanto no
`application/x-www-form-urlencoded` quanto no `multipart/form-data`, na ordem em que
veio e com os valores vazios; qualquer outra propriedade fica com o **último** valor
não vazio.

No CSV, o texto em UTF-8 é lido como veio (antes, no Delphi, cada acento virava dois
caracteres errados), e um cabeçalho que repete uma coluna (`a,a`) é recusado com 400.

Ao responder vale o `Accept` com `q=` (`q=0` recusa um tipo); ninguém serve, **406**.
Um formatador seu herda de `TRALObjectFormatter` e entra com `RALRegisterFormatter`.
`RALPreferredLanguage(ARequest.GetHeader('Accept-Language'), ['pt-BR', 'en'])` escolhe o
idioma.

## Nomes e opções

`RALObjectSettings.JSON` (ou o componente `TRALObjectSettings`): `Naming` (`onAsIs`,
`onCamel` → `valorTotal`, `onSnake` → `valor_total`, `onKebab`, `onLower`), `EnumAs`,
`DateFormat` (ISO local, ISO UTC, Unix), `SkipNil`, `SkipDefault`, `IgnoreUnknown`,
`MaxDepth` (corta ciclos), `NullAs`, `ValidationStatus` (422) e `UnreadableStatus` (400).
`RALRegisterPropertyName(TClasse, 'Tipo', 'type')` fixa um nome; com atributos (Delphi
2010+) `[JSONName('type')]` e `[JSONIgnore]` fazem o mesmo.

`NullAs = naClear` com um `null` numa propriedade de objeto grava `nil` nela; o objeto
que estava lá só é liberado pelo RAL quando a propriedade escreve direto no campo
(`write FEndereco`). Com um setter (`write SetEndereco`), quem decide o destino do
objeto antigo é o setter (libere-o lá, se ele é do seu DTO). Um objeto lido para uma
propriedade que estava `nil` é preenchido antes de ir ao setter, e o RAL o libera se o
setter só copiou (`Assign`) os dados.

Os nomes de cada classe são calculados uma vez (e de novo depois de um
`RALRegisterPropertyName`), e cada padrão de validação é compilado uma vez: ler mil
objetos de 30 propriedades caiu de ~800 ms para ~18 ms no Delphi.

## Cliente tipado

```pascal
Api := TRALObjectClient.Create(Cliente);         // Cliente: um TRALClient
if Api.Post('/pedidos', Pedido, Resposta) = 201 then ...
Api.Get('/pedidos/7', Pedido);                    // lê a resposta 2xx no objeto
```

`LastText` guarda o corpo da última resposta (o `problem+json` de um erro). Para
descrever a API como interface, veja [controllers](controllers).

## Importar OpenAPI

```bash
ralopenapi petstore.json PetStore.pas
```

Gera uma unidade com uma classe `TRALObject` por `components/schemas` (com `allOf` como
herança, arrays de referência como listas registradas, os nomes da API registrados) e um
cliente com um método por operação. Lê JSON (OpenAPI 3.0 e 3.1); `oneOf`/`anyOf` viram
texto. Em código: `RALOpenAPIToPascal(Texto, RALOpenAPIOptions('MinhaUnit'))`.

## Swagger

Uma rota com `BodyClass` ou `ResponseClass` aparece no Swagger com o esquema da classe
em `components/schemas` (as regras de validação viram `required`, `maxLength`,
`pattern`...), e os 400/422. O módulo Swagger também serve `swagger.yaml`.

## Erros comuns

| sintoma | causa |
|---|---|
| propriedades aninhadas nil, AV no handler | a classe não descende de `TRALObject` (o `Create` dela não roda) |
| 500 "BodyClass ... não está registrada" | falta `RALRegisterObjectClass` (ou `RegisterClass`) |
| 500 "RALModuleObjectsPackage não está ligado" | a unit `RALObjectBinding` não está no projeto |
| lista vazia no JSON | `TObjectList` sem `RALRegisterListClass` |
| datas uma hora fora | `DateFormat` diferente dos dois lados; ISO com offset é o padrão |

## Veja também

- [Validação](validacao)
- [Controllers por atributos](controllers)
- [Swagger](swagger)
- [Ler o pedido e responder](pedido-resposta)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `ObjectClientExample`: objetos indo e voltando como JSON ([`Delphi/Console/ObjectClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ObjectClientExample) e [`Lazarus/Console/ObjectClientExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ObjectClientExample)).
- `OpenAPIImportExample`: unit Pascal gerada de um openapi.json ([`Delphi/Console/OpenAPIImportExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/OpenAPIImportExample) e [`Lazarus/Console/OpenAPIImportExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/OpenAPIImportExample)).
- `ObjectsExample`: objetos no corpo, validação ([`Delphi/Console/ObjectsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ObjectsExample) e [`Lazarus/Console/ObjectsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ObjectsExample)).
