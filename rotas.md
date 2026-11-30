[Home](home) \> Rotas e parâmetros
# Rotas e parâmetros

> Vale para a 1.1 em diante · Delphi e Lazarus · Nível: iniciante

**Em uma frase:** a rota diz qual endereço o servidor atende, com quais métodos, e
qual código responde.

**Você vai precisar:** ter feito o [Primeiro servidor](quick-examples).

## Criar uma rota

```pascal
Servidor.CreateRoute('clientes', ListarClientes, 'lista os clientes');
```

- `'clientes'` → atende `/clientes`. Subníveis à vontade: `'api/v1/clientes'`.
- `ListarClientes` → o procedimento que responde. Pode ser um método de um
  formulário ou um procedimento solto (como no primeiro exemplo).
- o terceiro parâmetro é a descrição, que aparece no [Swagger](swagger).

No Lazarus sem `{$MODE DELPHI}`, ponha `@` antes do nome: `@ListarClientes`. O
código do próprio RAL escreve assim: `{$IFDEF FPC}@{$ENDIF}ListarClientes`.

O procedimento sempre tem esta forma:

```pascal
procedure TForm1.ListarClientes(ARequest: TRALRequest; AResponse: TRALResponse);
begin
  AResponse.Answer(HTTP_OK, '[{"id":1,"nome":"Ana"}]', rctAPPLICATIONJSON);
end;
```

## Escolher os métodos

Por padrão uma rota aceita todos os métodos. Para limitar:

```pascal
Servidor.CreateRoute('clientes', ListarClientes).AllowedMethods := [amGET, amPOST];
```

Atalho, desde a `1.2`, que permite encadear:

```pascal
Servidor.CreateRoute('clientes', ListarClientes).Allow([amGET, amPOST]).SkipAuth([amGET]);
```

| Propriedade | O que faz |
|---|---|
| `AllowedMethods` / `Allow([...])` | métodos aceitos; os outros respondem **405** (antes da `1.2`, 404) |
| `SkipAuthMethods` / `SkipAuth([...])` | métodos que **não** pedem login, mesmo com [autenticação](autenticacao) ligada (ex.: GET público, POST com senha) |

Métodos: `amGET`, `amPOST`, `amPUT`, `amPATCH`, `amDELETE`, `amHEAD`, `amOPTIONS`,
`amTRACE`, `amALL` (todos). Precisa de `RALTypes` no `uses`. Na 2.0 🚧 há também
`amQUERY` (um GET com corpo): veja [Rotas avançadas](rotas-avancadas).

> [!NOTE]
> `OPTIONS` é respondido pelo próprio RAL para o [CORS](plugins): você não
> precisa tratar.

## Parâmetro no caminho: `/clientes/7`

Escreva o nome do parâmetro com `:` na frente:

```pascal
Servidor.CreateRoute('clientes/:id', BuscarCliente);

procedure TForm1.BuscarCliente(ARequest: TRALRequest; AResponse: TRALResponse);
var
  vId: Integer;
begin
  vId := ARequest.ParamByName('id').AsInteger;   // 7
  AResponse.Answer(HTTP_OK, Format('{"id":%d}', [vId]), rctAPPLICATIONJSON);
end;
```

Na 2.0 🚧 o parâmetro pode conferir o próprio tipo (`'clientes/:id<int>'`), ter
restrições, ser opcional (`:status?`) ou pegar o resto do caminho (`*caminho`): veja
[Rotas avançadas](rotas-avancadas).

Na 2.0 🚧 o valor do caminho vence. Se o cliente mandar também `?id=1` ou um
cabeçalho `id:`, `ParamByName('id')` continua devolvendo o que veio no caminho (o que
o `<int>` ou o `range` conferiu). A query de mesmo nome é descartada; o cabeçalho
continua lá, em `GetHeader('id')`.

## Parâmetro na URL: `/clientes?cidade=Recife`

Não precisa declarar nada: `ARequest.ParamByName('cidade').AsString`. O mesmo
`ParamByName` lê campos de formulário, cabeçalhos e cookies. Detalhes em
[Ler o pedido e responder](pedido-resposta).

> [!WARNING]
> `ParamByName` devolve `nil` quando o parâmetro não veio. Antes de ler, teste:
> `if ARequest.ParamByName('cidade') <> nil then ...`

## Um código por método na mesma rota

Desde a 1.1, duas rotas podem ter o mesmo endereço com métodos diferentes:

```pascal
Servidor.CreateRoute('clientes', ListarClientes).AllowedMethods := [amGET];
Servidor.CreateRoute('clientes', CriarCliente).AllowedMethods := [amPOST];
```

## Documentar os parâmetros

`InputParams` (o que a rota recebe) e `OutputParams` (o que ela devolve, `1.2`)
listam os parâmetros na ordem certa. O [Swagger](swagger) mostra os de entrada. Na
rota, `ARequest.Route` (`1.2`) dá acesso à rota que está respondendo.

## Rotas pelo Object Inspector

Com o servidor no formulário: dois cliques em `Routes`, **Add**, preencha `Route`
(`clientes/:id`), `AllowedMethods`, e dê dois cliques no evento `OnReply` para
escrever o código.

## Rotas com o servidor rodando

Na 2.0 🚧, com o servidor ativo, as rotas **só crescem**. Acrescentar uma rota é
permitido e seguro com pedidos em andamento; mudar ou tirar uma rota que já está no ar
não é: o caminho, os métodos, o handler, os parâmetros, as regras, a descrição, a
posição na lista, liberar a rota, `Routes.Delete`/`Clear`, acrescentar ou mudar um grupo
e mudar o `Domain` de um módulo levantam `ERALException` com o código `ecRouteInUse`
(1078), e tudo fica como estava. Para mudar uma rota, pare o servidor (ou reinicie).

Uma rota criada com `CreateRoute` num servidor rodando já está no ar quando o
`CreateRoute` volta; para encadear `Allow`, `SkipAuth` ou `InGroup`, monte-a entre
`Routes.BeginUpdate` e `Routes.EndUpdate` - ela vai ao ar inteira no `EndUpdate`:

```pascal
Servidor.Routes.BeginUpdate;
try
  Servidor.CreateRoute('/novo', Novo).Allow([amGET]).SkipAuth([amGET]);
finally
  Servidor.Routes.EndUpdate;
end;
```

Um módulo ligado a um servidor rodando é iniciado (`ServerActivating`) antes de os
pedidos chegarem a ele, e as rotas dele entram em uso a partir daí; desligado, elas
voltam a poder mudar.

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| 404 | o endereço não bate com nenhuma rota | confira a grafia; `:id` precisa de um valor (`/clientes/7`) |
| 404 em `/admin%20` (ou `/admin` com TAB no fim) | na 2.0 🚧 os segmentos do caminho não são mais aparados | o endereço tem de ser o da rota, sem brancos |
| 405 | o método não está em `AllowedMethods` | acrescente o método |
| 401 numa rota que devia ser pública | autenticação ligada no servidor | `SkipAuth([amGET])` na rota |
| Access violation ao ler um parâmetro | `ParamByName` devolveu `nil` | teste antes de usar |
| `[RAL 1078] The route ... is in use by an active server` | a rota de um servidor rodando foi mudada ou tirada | pare o servidor para mudar, ou monte as rotas novas entre `Routes.BeginUpdate` e `Routes.EndUpdate` ([Rotas com o servidor rodando](#rotas-com-o-servidor-rodando)) |

## Veja também
- [Ler o pedido e responder](pedido-resposta)
- [Autenticação](autenticacao)
- [Criando um módulo](criar-modulo): um grupo de rotas reaproveitável
