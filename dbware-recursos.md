[Home](home) \> [Banco de dados (DBWare)](dbware) \> Recursos REST sobre tabelas 🚧
# Recursos REST sobre tabelas (data API)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** o `TRALDBCrudModule` serve tabelas e views como recursos REST prontos
(listar, ler, inserir, trocar, alterar, apagar), com filtros, ordem e paginação pela URL,
sem você escrever uma rota nem um `SELECT`.

**Você vai precisar:** o pacote do módulo de banco da 2.0 (`RALDBPackage` + o link do seu
componente de acesso: FireDAC, Zeos ou SQLDB), um `TRALDBModule` já configurado (ver
[DBWare](dbware)) e um motor.

## O que é

- É REST sobre tabelas: `GET /clientes`, `GET /clientes/1`, `POST`, `PUT`, `PATCH`, `DELETE`.
- Toda SQL é **gerada pelo RAL, com parâmetros**: valores da URL e do corpo nunca entram
  no texto da SQL.
- Todo **nome** que vem da URL (coluna de filtro, `_sort`, `_fields`, chave do corpo) passa
  pelo **catálogo** da tabela, lido do próprio banco. Nome que o catálogo não conhece é 400.
  Por isso não há injeção de SQL pelos nomes.
- O banco, o driver e o pool são os do `TRALDBModule` que você ligar.

## Como ligar

Solte um `TRALDBCrudModule` (paleta **RAL - Modules**), ligue o `Server` e aponte o
`DBModule` para um `TRALDBModule` existente. Depois monte os `Resources`.

```pascal
Crud.DBModule := DBModule1;
Res := Crud.Resources.AddResource('/produtos', 'produtos');
Res.VersionField := 'versao';
```

| propriedade do módulo | |
|---|---|
| `DBModule` | o `TRALDBModule` cujo driver, conexão e pool os recursos usam |
| `Resources` | a lista de recursos |
| `TotalCount` | `True`: as listas respondem `X-Total-Count` (um `COUNT` a mais por lista). Falso por padrão |
| `FilterSyntaxes` | as sintaxes de filtro aceitas na URL: `[fsSimple, fsRQL]` por padrão |
| `CatalogLife` | minutos que o catálogo de uma tabela fica em cache; 0 lê a cada pedido. Padrão 10. Um catálogo relido não é liberado enquanto um pedido ainda o usa. |
| `Storage` | saída em storage (veja abaixo) |
| `TenantMode`, `TenantClaim`, `TenantHeader`, `TenantIdle` | multi-inquilino (veja abaixo) |
| `OnGetTenant`, `OnGetTenantDatabase` | eventos do multi-inquilino |

Cada item de `Resources`:

| propriedade | |
|---|---|
| `Route` | o caminho, como `/produtos`, sob o `Domain` do módulo |
| `TableName` | a tabela ou view (`esquema.nome` vale) |
| `KeyFields` | as colunas da chave, separadas por vírgula; vazio = a chave primária do catálogo. Chave composta viaja como `1,ABC` na URL |
| `Operations` | o que o recurso responde: `roList`, `roGet`, `roInsert`, `roUpdate`, `roPatch`, `roDelete` (todas por padrão) |
| `Fields` | as colunas servidas, uma por linha; vazio = todas menos `HiddenFields` |
| `HiddenFields` | colunas que nunca são lidas nem escritas |
| `ReadOnlyFields` | colunas lidas, nunca escritas |
| `Roles` | papéis que podem usar o recurso (qualquer um deles, separados por vírgula); vazio = todos |
| `ReadRoles`, `WriteRoles` | papéis só da leitura ou só da escrita; vazio = `Roles` |
| `MaxPageSize` | o máximo de linhas de uma lista (100 por padrão) |
| `DefaultSort` | a ordem das listas sem `_sort`, escrita como o `_sort` (`-preco,nome`) |
| `BaseFilter` | uma condição SQL **sua** (de confiança) somada a todo comando do recurso, como `ativo = 1` |
| `SelectSQL` | um `SELECT` seu no lugar da tabela; só leitura. Filtro, ordem e página valem sobre as colunas dele |
| `VersionField` | coluna inteira que cresce de um a cada escrita; vira o ETag (veja [concorrência](#concorrência-otimista)) |
| `TenantField` | a coluna do inquilino, com `TenantMode = tmColumn` |
| `OnBeforeInsert`, `OnBeforeUpdate`, `OnBeforeDelete` | antes da escrita: altere os valores ou marque `AAllow := False` (responde 403) |
| `OnAfterWrite` | depois de inserir, trocar, alterar ou apagar, com o registro como ficou (nil no delete) |

Papéis vêm da identidade do pedido; ver [autenticação](autenticacao).

### Ler colunas

Em vez de digitar `Fields` e `KeyFields` à mão, clique com o botão direito no
`TRALDBCrudModule` e escolha **Ler colunas** (em inglês, *Read columns*). Para cada recurso
com `TableName` ou `SelectSQL`, o verbo lê as colunas do catálogo do banco do `DBModule` e
as põe em `Fields` (todas: apague depois as que não quiser servir) e, se `KeyFields` está
vazio, preenche com a chave primária. A IDE mostra quantas colunas leu em cada recurso, ou
o erro. Em código:

```pascal
N := Crud.ReadColumns(Res); // devolve a quantidade de colunas
```

`ReadColumns` levanta erro sem `DBModule` ou quando a tabela não existe.

## Rotas e códigos

| pedido | faz | resposta |
|---|---|---|
| `GET /rota` | lista (com filtros) | 200, array JSON |
| `GET /rota/chave` | lê um registro | 200 e `ETag` (com `VersionField`); 404 se não existe |
| `POST /rota` | insere; o corpo é um objeto JSON | 201, `Location: /rota/chave` e o registro; 201 sem corpo quando a chave gerada pelo banco não pode ser lida de volta (veja [chave gerada](#chave-gerada)): a linha entrou, não repita o pedido |
| `PUT /rota/chave` | troca o registro; o que o corpo não traz vira nulo | 200 e o registro |
| `PATCH /rota/chave` | altera só o que o corpo traz | 200 e o registro |
| `DELETE /rota/chave` | apaga | 204; 404 se não existe |

| código | quando |
|---|---|
| 400 | filtro, coluna ou valor inválido; coluna oculta ou só de leitura no corpo; chave gerada pelo banco enviada no corpo |
| 403 | sem o papel; recurso de `SelectSQL` escrito; evento `OnBefore*` recusou; sem inquilino |
| 404 | o registro não existe (ou é de outro inquilino) |
| 405 | a operação não está em `Operations` |
| 409 | chave duplicada ou violação de unicidade |
| 412 | `If-Match` não bate com a versão atual |
| 429 | o pool de conexões do `DBModule` (ou do inquilino) esgotou (`PoolOptions.WaitTimeout`) |

Os erros vêm como problema RFC 9457 (`application/problem+json`).

## Chave gerada

Num `POST` que não manda toda a chave, o registro criado volta com a chave que o
banco gerou (identidade, sequência, default ou trigger), e o `Location` aponta para ele:

| banco | como a chave é lida |
|---|---|
| Firebird, PostgreSQL | `insert ... returning` com todas as colunas da chave |
| SQLite | `select` das colunas da chave `where rowid = last_insert_rowid()` |
| MySQL, MariaDB | pela coluna auto-incremento e `last_insert_id()` |

Um insert que um trigger faz em outra tabela não muda o que é lido (antes, no
PostgreSQL, `lastval()` devolvia a sequência do trigger, e a resposta era outro
registro). Chave composta enviada pela metade e chave texto com default também voltam.
Quando não dá para saber a chave (MySQL sem coluna auto-incremento, recurso sem chave)
ou a leitura de volta falha depois que a linha entrou (tabela SQLite `WITHOUT ROWID`
com a chave vinda de um `DEFAULT`), a resposta é 201 sem corpo: o registro foi
gravado, não repita o pedido.

## Filtros da URL

### Sintaxe simples

`coluna=valor` compara por igualdade; um sufixo muda a operação.

| na URL | significa |
|---|---|
| `preco=10` | igual |
| `preco_gt=10` | maior que |
| `preco_gte=10` | maior ou igual |
| `preco_lt=10` | menor que |
| `preco_lte=10` | menor ou igual |
| `preco_ne=10` | diferente |
| `nome_like=Ana%` | `LIKE` (sem distinguir maiúsculas) com o seu padrão |
| `nome_cont=ana` | contém |
| `nome_sw=ana` | começa com |
| `nome_ew=ana` | termina com |
| `id_in=1,2,3` | está na lista (separada só por vírgula: `cidade_in=Sao Paulo,Recife` são dois valores) |
| `id_nin=1,2` | não está na lista |
| `email_null=true` | é nulo (`false`: não é nulo) |

Vários filtros se juntam com E. Controles (começam com `_`):

| na URL | significa |
|---|---|
| `_sort=-preco,nome` | ordem; `-` é decrescente |
| `_limit=10` e `_offset=20` | página por deslocamento |
| `_page=3` e `_per_page=10` | página por número |
| `_fields=id,nome` | só essas colunas |

O tamanho da página nunca passa de `MaxPageSize`, e `_page` conta páginas desse
tamanho: `_page=3` sozinho é a terceira página de `MaxPageSize` linhas.
Filtros e `_sort` só aceitam colunas que o recurso deixa ler (nunca `HiddenFields`,
colunas fora de `Fields` nem o `TenantField`): as outras dão 400, como uma coluna que
não existe. O `DefaultSort`, que é seu, pode usar qualquer coluna. Com `TotalCount`, a lista responde o
total sem paginar em `X-Total-Count`. Um `_` desconhecido é 400.

### RQL

Na sintaxe RQL o filtro todo vai num parâmetro `rql`:
`/produtos?rql=and(eq(categoria,a),or(gt(preco,5),isnull(estoque)),not(eq(id,9)))`.

| operador | |
|---|---|
| `and(...)`, `or(...)`, `not(...)` | grupos |
| `eq`, `ne`, `lt`, `le`, `gt`, `ge` | comparações: `eq(campo,valor)` |
| `like`, `contains`, `starts`, `ends` | texto |
| `in(campo,a,b)`, `out(campo,a,b)` | está / não está na lista |
| `isnull(campo)`, `notnull(campo)` | nulidade |
| `sort(-campo,outro)` | ordem |
| `limit(tamanho,deslocamento)` | página |

Valor com vírgula ou parêntese vai entre aspas simples: `eq(nome,'a,b')`.

Os grupos `and`, `or` e `not` aninham no máximo 64 níveis (`RALDBFilterMaxNesting`):
mais fundo é recusado com 400, em vez de estourar a pilha do servidor.

`sort()` e `limit()` valem só no nível de fora, ao lado dos grupos
(`rql=and(eq(categoria,a)),sort(-preco),limit(10)`); dentro de `and`, `or` ou `not`
o pedido é recusado com 400.

### Escolher a sintaxe

`FilterSyntaxes` diz quais valem no módulo. O pedido escolhe com o parâmetro
`filter-syntax` (`simple` ou `rql`) ou o cabeçalho `X-RAL-Filter-Syntax`; o parâmetro
vence o cabeçalho.

## Documentação no Swagger

Com um `TRALSwaggerModule` no mesmo servidor ([Swagger e Postman](swagger)), cada recurso
aparece com o JSON Schema tirado do catálogo do banco:

| pedido | esquema |
|---|---|
| `GET /rota` | array de registros |
| `GET /rota/chave` | o registro |
| `POST` | corpo com as colunas graváveis e `required` nas colunas `NOT NULL` sem valor padrão; resposta 201 |
| `PUT` | o mesmo corpo, com `required`; resposta 200 |
| `PATCH` | o mesmo corpo, sem `required` |
| `DELETE` | resposta 204 |

Ficam fora do corpo as colunas de autoincremento, `ReadOnlyFields`, `VersionField`,
`TenantField` e as ocultas. Os tipos seguem o banco (OpenAPI 3.1): `integer` (`int64` para
`bigint`), `number`, `boolean` e `string`; datas são `string` com `format: date-time`, blobs
são `string` com `format: byte` (base64) e `varchar` leva `maxLength`. Coluna que aceita
nulo vira `["tipo","null"]`; chave nunca é nula. Se a conexão falha na hora de gerar a
documentação, ela sai sem os esquemas, nunca com erro. Um blob vai e volta em base64
(texto que não é base64 dá 400), e um `NUMERIC`/`DECIMAL` com todos os dígitos, sem
passar por `Double`.

## Concorrência otimista

Com `VersionField` (uma coluna inteira, por exemplo `versao integer default 1`):

- toda resposta de registro traz `ETag: "N"`;
- todo `PUT`/`PATCH` soma 1 à coluna;
- mande `If-Match: "N"` na escrita; se outro já mudou o registro, a resposta é **412** e
  nada é gravado. Sem `If-Match` (ou com `*`) a escrita passa.

## Multi-inquilino

`TenantMode` diz onde vivem os dados de cada inquilino:

| modo | como isola |
|---|---|
| `tmNone` | sem inquilinos (padrão) |
| `tmColumn` | uma coluna em cada tabela (`TenantField` do recurso): todo comando filtra por ela e todo insert a preenche |
| `tmSchema` | um esquema por inquilino no mesmo banco (PostgreSQL `search_path`, MySQL `USE`), desfeito quando a conexão volta ao pool; se desfazer falha (ou é MySQL sem `Database` no `DBModule`), a conexão é fechada e nunca vai para o pedido de outro inquilino. Em outro banco o pedido responde 500 (`[RAL 6018]`) |
| `tmDatabase` | um banco por inquilino; `OnGetTenantDatabase` aponta um driver novo (configurado como o `DBModule`) para o banco dele. Os pools sem pedido em andamento e ociosos por mais de `TenantIdle` segundos são liberados (a verificação roda no máximo uma vez por segundo) |

O nome do inquilino vem de `TenantClaim` (da identidade), depois de `TenantHeader`, e
`OnGetTenant` pode trocá-lo; nome vazio recusa o pedido com 403.

> [!WARNING]
> A SQL que o **cliente** manda no DBWare clássico (o `SELECT` do dataset) não passa por
> este módulo e só é isolada por inquilino nos modos `tmDatabase` e `tmSchema`. Em
> `tmColumn` ela enxerga todas as linhas.

## Saída em storage

Ligue `Storage` a um `TRALStorageLink` (ver [Storage XML](storage-xml) e [DBWare](dbware)).
A lista responde nesse formato quando o `Accept` do pedido traz o tipo do storage; sem ele,
JSON.

## Catálogo e bancos

O catálogo (`RALDBTableInfo`) lê do banco as colunas, tipos, chave primária, se aceitam
nulo, valor padrão e o que o próprio banco preenche (identidade, sequência, `auto_increment`,
`rowid`). No SQLite o tamanho e a escala vêm do tipo declarado (`varchar(60)`,
`numeric(10,2)`). Cada banco tem seu dialeto para aspas, paginação e `LIKE` sem maiúsculas:

| banco | paginação | detalhe |
|---|---|---|
| Firebird 3+ | `ROWS a TO b` | |
| PostgreSQL | `LIMIT/OFFSET` | `ILIKE` |
| MySQL e MariaDB | `LIMIT/OFFSET` | identificadores com crase |
| SQLite | `LIMIT/OFFSET` | `upper(...) like upper(...)` |

Testado de verdade com **SQLite** e **Firebird** (pelo serviço), em SQLDB (Lazarus) e
FireDAC (Delphi). No Firebird os nomes saem como o catálogo os escreve (`ID`, `NOME`,
em maiúsculas para tabela criada sem aspas); a URL acha a coluna em qualquer caixa.
No Lazarus o SQLDB do FPC 3.2.2 ainda grava um `NUMERIC(18,4)` do Firebird passando
por `Double` (limite do `ibconnection`). PostgreSQL e MySQL/MariaDB têm o dialeto
escrito, mas ainda **sem teste contra o banco**.

## Erros comuns

| sintoma | causa |
|---|---|
| 400 num filtro | a coluna não existe no catálogo, é `HiddenFields` ou fora de `Fields`, ou o valor não cabe no tipo |
| 400 no `POST` | o corpo traz a chave que o banco gera, ou coluna oculta/só de leitura |
| 403 no `POST` de um recurso de `SelectSQL` | o recurso é só leitura |
| 405 | a operação não está em `Operations` |
| 412 em toda escrita | o `If-Match` é de uma versão antiga: leia o registro de novo |
| `X-Total-Count` não vem | `TotalCount` está desligado |
| 500 "DBModule is not set" | falta ligar o `DBModule` |

## Veja também

- [Banco de dados (DBWare)](dbware) e [Stored procedures](stored-procedures)
- [Autenticação](autenticacao), para os papéis
- [Swagger e Postman](swagger)
- O exemplo `DataAPIExample` (PascalRAL-Samples) usa estes recursos e agora tem Swagger.
