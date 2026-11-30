[Home](home) \> GraphQL 🚧
# GraphQL

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** o `TRALGraphQLModule` é um endpoint GraphQL (especificação de outubro de
2021): você escreve o esquema em SDL, liga um resolver a cada campo que precisa de um, e
o RAL valida, executa e responde. Abrindo o endereço no navegador aparece o GraphiQL.

**Você vai precisar:** o pacote `RALModuleGraphQLPackage` (componente
`TRALGraphQLModule`, paleta `RAL - Modules`). Para ter tabelas do banco como tipos,
também o `RALModuleGraphQLDBPackage` (`TRALGraphQLDBBinding`), que requer o DBWare.

## O esquema e os resolvers

```pascal
uses RALGraphQLExecutor, RALGraphQLModule;

GraphQL := TRALGraphQLModule.Create(Self);
GraphQL.Schema.Text :=
  'type Book { id: ID! title: String! author: Author }'#10 +
  'type Author { name: String! }'#10 +
  'type Query { books(author: String): [Book!]! book(id: ID!): Book }';
GraphQL.Resolvers.AddResolver('Query', 'books', ListarLivros);
GraphQL.Resolvers.AddResolver('Book', 'author', AutorDoLivro);
GraphQL.Server := Servidor;      // POST e GET em /graphql (Path)

procedure TForm1.ListarLivros(AInfo: TRALGraphQLResolve);
begin
  // o resolver responde JSON; os campos de baixo (id, title) leem esse JSON
  AInfo.ReturnJSON('[{"id":"1","title":"Dom Casmurro","author":"Machado"}]');
end;

procedure TForm1.AutorDoLivro(AInfo: TRALGraphQLResolve);
begin
  // AInfo.Parent é o livro que o resolver de cima devolveu
  AInfo.ReturnJSON('{"name":' + TRALJSONObject(AInfo.Parent).Find('author').ToJSON + '}');
end;
```

- Um campo **sem resolver** lê o campo do mesmo nome no JSON do pai. Só precisa de
  resolver o que é calculado, vem de outro lugar ou recebe argumentos.
- Os argumentos chegam já convertidos para o tipo e com os valores padrão:
  `AInfo.Arg('id')`, `ArgAsString`, `ArgAsInteger`, ou o objeto `AInfo.Args`.
- Para responder, use `ReturnJSON`, `ReturnText`, `ReturnInteger`, `ReturnFloat`,
  `ReturnBoolean`, `ReturnValue` ou `ReturnNull`. `AInfo.Fail('mensagem')` (ou uma
  exceção) deixa o campo nulo e põe o erro em `errors`, com `path` e `locations`.
- `AInfo.Request` é o `TRALRequest` (cabeçalhos, usuário autenticado);
  `GraphQL.Context` é um objeto seu que chega em todos os resolvers.
- Interfaces e unions: o valor diz o tipo em `"__typename"`, ou responda no
  `OnResolveType`.

## O que o executor faz

| | |
|---|---|
| Consultas | aliases, argumentos com padrão, fragmentos (nomeados e inline), `@skip`/`@include`, variáveis (com padrão e conversão), `operationName`, `__typename` |
| Mutações | rodam em série; só por POST (um GET de mutação é **405**) |
| Erros | o campo com erro fica `null`; um campo não nulo que falha anula o objeto de cima, até achar um campo que aceite nulo |
| Validação | campos e argumentos que não existem, argumentos obrigatórios, seleção em folha ou faltando, fragmentos desconhecidos ou em ciclo, variáveis não declaradas, diretivas desconhecidas: o pedido nem roda. Cada fragmento é validado e medido **uma vez**, por mais spreads que tenha: fragmentos que espalham o anterior duas vezes custam o mesmo que um documento sem fragmentos |
| Introspecção | `__schema`, `__type`, descrições, `@deprecated`, `@specifiedBy`: o GraphiQL e os geradores de código leem o esquema. `Introspection := False` desliga `__schema` e `__type` onde o esquema não é público; `__typename` sempre responde |
| Limites | todos antes de rodar e ligados por padrão; `0` desliga cada um. `MaxDepth` (15) e `MaxComplexity` (1000 campos, cada spread contando os campos do fragmento) para os seus campos; `MaxTokens` (50000) para o documento, que para o parser antes de ocupar memória; `MaxErrors` (100) para a validação, que para com um erro a mais avisando. Aninhamento acima de 256 níveis (seleções, listas, objetos, tipos, e seleções com os fragmentos expandidos) é recusado sempre: é o que protege a pilha. A introspecção fica fora de `MaxDepth`/`MaxComplexity` (o GraphiQL funciona com limites apertados), mas tem os seus: 500 campos, 20 níveis, e `__schema`, `__Type.fields`, `__Type.inputFields`, `__Type.interfaces` e `__Type.possibleTypes` uma vez cada por operação (a do GraphiQL usa 190 campos em 13 níveis) |
| Assinaturas | ainda não (ficam para o WebSocket) |

## HTTP

- `POST` com `application/json` (`{"query", "variables", "operationName"}`) ou com
  `application/graphql` (o corpo é a consulta).
- `GET ?query=...&variables=...` só para consultas.
- Quem pede `Accept: application/graphql-response+json` recebe **400** quando o pedido
  nem roda (erro de sintaxe ou validação); com `application/json` é sempre 200, como os
  clientes antigos esperam.
- `GraphiQL` (ligado): um GET do navegador sem consulta recebe a página do GraphiQL
  (carregada da CDN unpkg). Desligue em produção se não quiser expor o editor.
- A exceção de um resolver segue o `HideErrorDetails` do servidor (ligado por padrão):
  o cliente recebe o texto genérico, não a mensagem do banco com tabela e SQL. Uma
  mensagem sua vai por `AInfo.Fail('...')`, como está. Sem servidor (`Module.Execute`
  direto), a mensagem vai inteira.
- `variables` que não é JSON é erro do pedido (`Variables are invalid JSON.`, 200 ou
  400 conforme o `Accept`), não mais 500.
- Um `TRALLimitsPlugin.MaxRequestSize` de 1 MB no endpoint basta para qualquer
  documento que caiba em `MaxTokens`.

## Tabelas do banco como tipos (`TRALGraphQLDBBinding`)

```pascal
uses RALGraphQLDB;

Binding := TRALGraphQLDBBinding.Create(Self);
Binding.DBModule := RALDBModule1;       // driver e pool do DBWare
Binding.Tables.Add('clientes=Cliente'); // tabela=Tipo (só a tabela: o nome com maiúscula)
Binding.MaxRows := 100;
Binding.Module := GraphQL;
```

Para cada tabela, o catálogo do banco vira um tipo (uma coluna, um campo, com o tipo e
o "não nulo" da coluna; a chave é `ID!`) e entram dois campos em `Query`:

```graphql
clientes(limit: Int = 100, offset: Int = 0, orderBy: String, id: ID, nome: String, ...): [Cliente!]!
cliente(id: ID!): Cliente
```

- Os filtros são por igualdade de coluna, sempre com parâmetros; `orderBy` só aceita uma
  coluna da tabela com `asc` ou `desc`; `limit` nunca passa de `MaxRows`.
- Um `NUMERIC`/`DECIMAL` responde com todos os dígitos (o `Float` do GraphQL leva o
  texto, não um `Double`) e um argumento decimal vai ao banco com os dígitos que
  vieram. No Firebird os campos têm os nomes do catálogo (`ID`, `NOME`).
- O seu SDL pode acrescentar campos ao tipo gerado com `extend type Cliente { ... }` e
  ligar resolvers a eles (eles leem a linha em `AInfo.Parent`).
- O catálogo é lido quando o esquema é montado (servidor subindo ou primeiro pedido):
  uma tabela que não existe para o servidor ali, com a mensagem.

Para esconder colunas e exigir um papel:

```pascal
Binding.HiddenFields.Add('clientes.senha_hash'); // nunca exposta
Binding.HiddenFields.Add('tenant');              // em todas as tabelas
Binding.Fields.Add('produtos.id');               // de produtos, só id e nome
Binding.Fields.Add('produtos.nome');
Binding.Roles := 'admin,gerente';                // quem pode ler estas tabelas
```

- `HiddenFields` tira a coluna do tipo, dos filtros, do `orderBy` e do próprio `select`
  (a consulta lista as colunas expostas, nunca `select *`): ela não sai do banco.
  `Fields`, quando cita colunas de uma tabela, expõe só essas. Uma chave oculta não tem
  o campo por chave.
- `Roles` (qualquer um, separados por vírgula; vazio = todos) é conferido na identidade
  do pedido antes de ler. Sem o papel, a resposta traz o erro
  `Not allowed to read "clientes".` e nenhuma linha (a lista é não nula, então o `null`
  sobe até `data`). Para papéis diferentes por tabela, use um binding por grupo de
  tabelas.
- Trocar `Tables`, `DBModule` ou chamar `Reload` com pedidos rodando é seguro: o pedido
  termina com as tabelas do esquema em que começou.

## Erros comuns

| Sintoma | Causa | Solução |
|---|---|---|
| o servidor não sobe | o SDL tem erro (tipo que não existe, sintaxe) | a mensagem diz qual tipo ou linha |
| `Cannot query field` | o campo não está no esquema, ou está em outro tipo | confira o SDL e o tipo de cima |
| `Abstract type ... must resolve` | um valor de interface ou union sem `__typename` | ponha `"__typename"` no JSON ou use `OnResolveType` |
| `Query is too deep` / `too complex` | passou de `MaxDepth`/`MaxComplexity` | aumente o limite ou divida a consulta |
| 405 no GET | mutação por GET | mande por POST |
| `Syntax Error: Document contains more than 50000 tokens.` | documento acima de `MaxTokens` | divida a consulta, passe listas grandes por `variables` ou aumente `MaxTokens` |
| `Document nests deeper than 256 levels` / `Selections nest deeper than 256 levels` | aninhamento acima do teto (com os fragmentos expandidos) | não há consulta legítima tão funda: confira o gerador |
| `Too many validation errors, error limit reached.` | passou de `MaxErrors` | corrija os primeiros erros; o resto costuma ser o mesmo |
| `Introspection may select "__Type.fields" only once.` | introspecção que se repete dentro de si mesma | peça a introspecção padrão (a do GraphiQL passa) |
| `Introspection is too complex` / `too deep` | mais de 500 campos ou 20 níveis de introspecção | idem |
| `GraphQL introspection has been disabled` | `Introspection` desligada | ligue em desenvolvimento |
| `Not allowed to read "..."` | o pedido não tem um papel de `Roles` do binding | autentique com o papel certo |

## Veja também

- [Recursos REST sobre tabelas](dbware-recursos): o mesmo banco em REST
- Exemplo: `GraphQLExample` (Delphi e Lazarus)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `GraphQLDBExample`: tabelas viram tipos GraphQL ([`Delphi/Console/GraphQLDBExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/GraphQLDBExample) e [`Lazarus/Console/GraphQLDBExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/GraphQLDBExample)).
