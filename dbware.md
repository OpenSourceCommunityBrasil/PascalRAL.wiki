[Home](home) \> Banco de dados (DBWare)
# Banco de dados pela rede (DBWare)

> Vale para a 1.1 em diante · Delphi e Lazarus · Nível: intermediário

**Em uma frase:** o cliente abre um dataset com um `SELECT` como se o banco fosse
local, mas quem fala com o banco é o servidor RAL.

**Você vai precisar:** os pacotes de banco instalados (`RALDBPackage` + o link do
seu componente de acesso: FireDAC, Zeos ou SQLDB; ver [Instalação](instalacao)) e o
driver do banco na máquina do **servidor** (ex.: `fbclient.dll` para Firebird).

```
 Cliente                                          Servidor
 TRALDBFDMemTable ─┐                              ┌─ TRALDBModule ── FireDAC/Zeos/SQLDB ── banco
 TRALDBConnection ─┼── TRALClient ── rede ── TRALServer
 TRALStorageBINLink┘
```

## No servidor

Coloque um `TRALDBModule` (paleta **RAL - Modules**) e configure:

| Propriedade | Exemplo | O que é |
|---|---|---|
| `Server` | `RALIndyServer1` | o servidor |
| `DatabaseLink` | `FireDAC`, `Zeos` ou `SQLDB` | o componente de acesso que o servidor usa |
| `DatabaseType` | `dtFirebird`, `dtSQLite`, `dtMySQL`, `dtPostgreSQL` | o banco |
| `Database`, `Hostname`, `Port`, `Username`, `Password` | `C:\dados\LOJA.FDB` | a conexão |
| `LibLocation` | `C:\Firebird\fbclient.dll` | a biblioteca cliente do banco, se não estiver no caminho padrão |
| `CharacterSet` | vazio | vazio = o padrão do driver (UTF8 no Firebird) |
| `ConnectionParams` | `busytimeout=10000` | parâmetros extras do driver, um por linha |
| `Domain` | `db` | prefixo das rotas: `/db/opensql`... (vazio = na raiz) |
| `OnValidateSQL` | — | **aprove ou recuse cada SQL**, e a consulta de catálogo do `gettables`/`getfields` ([Segurança](seguranca)) |
| `AllowAnySQL` `2.0 🚧` | `False` | `True`: sem `OnValidateSQL`, todo SQL do cliente roda (o comportamento do 1.x) |

E no `uses` (ou arrastando o componente do link): `RALDBModule`, `RALDBBase` (para
escrever `dtFirebird` no código) e o driver: `RALDBFireDAC`, `RALDBZeos` ou `RALDBSQLDB`.

O módulo cria as rotas `opensql`, `execsql`, `applyupdates`, `gettables`,
`getfields` e `getsqlfields`.

> [!WARNING]
> Na 2.0 o módulo **recusa o SQL do cliente** (403 `SQL from the client refused`) até
> você dizer o que roda: uma regra no `OnValidateSQL`, ou `AllowAnySQL := True` no
> Object Inspector. Com `AllowAnySQL` ligado e sem regra, qualquer cliente (logado, se
> houver [autenticação](autenticacao)) roda qualquer SQL, inclusive `DROP TABLE`.

### Pool de conexões (desde a 1.1)

Sem pool, cada pedido abre e fecha uma conexão com o banco. Com pool, elas são
reaproveitadas:

| `PoolOptions.` | O que faz |
|---|---|
| `Enabled` | liga o pool (desligado por padrão) |
| `MinSize` / `MaxSize` | mínimo mantido / máximo aberto |
| `WaitTimeout` | ms esperando uma conexão livre; passou disso, o cliente recebe **429** |
| `IdleTimeout`, `MaxLifetime`, `MaxUses` | quando fechar e renovar conexões |
| `ValidateOnAcquire` | testa a conexão antes de entregar |
| `PrepareOnActivate` `2.0 🚧` | abre `MinSize` conexões ao ligar o servidor |
| `ResetFullSession` `2.0 🚧` | ao devolver a conexão, desfaz a sessão inteira, não só a transação: no PostgreSQL `DISCARD ALL` e volta os ajustes que a sessão tinha ao conectar; no Firebird 4+ `ALTER SESSION RESET`; os dois chamam o `OnAfterConnect` de novo; no MySQL reconecta. Desligado por padrão (custa uma ou duas idas ao banco por pedido) |

O `ResetFullSession` foi testado no Firebird 5 (FireDAC e sqldb). PostgreSQL e MySQL não
foram testados (sem servidor na máquina de teste). Hipótese não testada: no sqldb com
PostgreSQL o `DISCARD ALL` pode ser recusado dentro da transação que o sqldb abre; nesse
caso o pool fecha a conexão, e a próxima começa do zero.

Bancos de verdade conferidos (30/11/2026), com FireDAC e com sqldb: Firebird 3, MySQL 8 e
PostgreSQL 18 (CRUD da Data API, stored procedures e a fila de jobs). No sqldb o MySQL vai pelo
conector 8.0 (o 5.1 recusa o cliente `libmysql` 8); um cliente MySQL 5.x precisa do conector da
versão dele.

Um `TBufDataset` comum (FPC) também recebe um storage (JSON, BIN, CSV, BSON, XML): o storage o cria
com `CreateDataset` depois de definir os campos.

## No cliente

1. Um `TRALClient` com `BaseURL` e motor ([O cliente](cliente)).
2. Um `TRALDBConnection` (paleta **RAL - Client Plugins**): `Client` = o `TRALClient`,
   `ModuleRoute` = o `Domain` do módulo (ex.: `/db`; vazio = `/`).
3. Um formato de transporte (paleta **RAL - Storage**): `TRALStorageBINLink`
   (binário, o mais rápido), `TRALStorageJSONLink`, `TRALStorageCSVLink`,
   `TRALStorageBSONLink` ou `TRALStorageXMLLink` `2.0 🚧` - XML, que no
   automático usa o formato nativo do FireDAC ou do `TBufDataset` quando os dois
   lados são do mesmo componente ([Storage XML](storage-xml)).
4. O dataset, conforme o componente de acesso do **cliente**:

| Dataset | IDE |
|---|---|
| `TRALDBFDMemTable` | Delphi, FireDAC |
| `TRALDBZMemTable` | Delphi e Lazarus, Zeos |
| `TRALDBBufDataset` | Lazarus, SQLDB |

```pascal
RALDBFDMemTable1.RALConnection := RALDBConnection1;
RALDBFDMemTable1.Storage := RALStorageBINLink1;
RALDBFDMemTable1.SQL.Text := 'select id, nome from clientes where cidade = :cidade';
RALDBFDMemTable1.Params.ParamByName('cidade').AsString := 'Recife';
RALDBFDMemTable1.Open;   // vai ao servidor
```

Ligue num `TDataSource` e numa grade como qualquer dataset.

### Gravar

```pascal
RALDBFDMemTable1.UpdateTable := 'clientes';   // a tabela que recebe as alterações
RALDBFDMemTable1.Edit;
RALDBFDMemTable1.FieldByName('nome').AsString := 'Ana Maria';
RALDBFDMemTable1.Post;
RALDBFDMemTable1.ApplyUpdates;                // envia ao servidor
```

Comandos sem retorno (`UPDATE`, `DELETE`, procedimentos): `SQL.Text := ...` e
`ExecSQL`.

## Stored procedures e "tudo ou nada" `2.0 🚧`

Com `ProcOptions.Enabled`, o módulo chama as procedures do banco pelo nome numa rota
só, `proc/<nome>` - para os datasets do RAL (`StoredProcName` + `ExecProc`) e para
qualquer cliente HTTP. `AutoCommit := False` no módulo, ou `StartTransaction`/`Commit`
no `TRALDBConnection`, gravam um pedido inteiro ou nada. Tudo em
[Stored procedures](stored-procedures).

> [!NOTE]
> Desde a `1.2`, `ApplyUpdates` e `ExecSQL` **levantam exceção** quando falham, e
> um `UPDATE`/`DELETE` que não acha exatamente um registro (alguém mudou ou apagou
> antes) é erro. Antes, a falha só ia para `OnError`. Para um `UpdateSQL` que mexe em
> vários registros de propósito, desligue `CountUpdatedRecords`.

## DAO do FireDAC (alternativa)

`TRALFDConnection` no servidor e `TRALFDQuery` no cliente (paleta **RAL - DAO**,
pacote `RALDBFireDACObjects`, `RALDBFireDACDAOPackage` na 2.0 🚧): o cliente usa um `TFDQuery` de verdade e o
`ApplyUpdates` do próprio FireDAC. Só Delphi com FireDAC nos dois lados. Tem
`OnValidateSQL` e, para o `ApplyUpdates`, `OnValidateApplyUpdates` (`1.2`). O
`TRALFDConnection` tem o mesmo `AllowAnySQL`, desligado por padrão: sem
`OnValidateSQL` nem ele, o SQL do `TRALFDQuery` é recusado com 403. Cada pedido do
`TRALFDQuery` roda num clone do `TRALFDConnection` (`CloneConnection`), aberto e
fechado ali: aponte o `ConnectionDefName` para uma definição de conexão do FireDAC com
`Pooled=True` (e ponha `FireDAC.Stan.Pool` no `uses` da aplicação, senão o FireDAC
recusa o pool), ou todo pedido conecta e faz login no banco.

## Falando com RAL mais antigo

A `1.2` envia NUMERIC/DECIMAL com todas as casas e datas com milissegundos, num
formato que versões anteriores não leem. Se o outro lado for mais velho:
`RALLegacyWire := True` (unit `RALDBTypes`; `RALStorageTypes` na 2.0 🚧) no lado novo.

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| `Malformed string` (Firebird) com acentos | charset errado | deixe `CharacterSet` vazio (o RAL usa UTF8) |
| 429 `Timed out waiting for a free database connection.` | o pool esgotou | aumente `MaxSize` ou `WaitTimeout` |
| 403 `SQL rejected by OnValidateSQL.` | `OnValidateSQL` recusou | confira a sua regra |
| 403 `SQL from the client refused` `2.0 🚧` | 2.0 sem `OnValidateSQL` e com `AllowAnySQL` desligado | escreva a regra, ou ligue `AllowAnySQL` |
| não acha a biblioteca do banco | `fbclient.dll`/`libpq.dll` fora do caminho | `LibLocation` |
| `ApplyUpdates: a statement affected 0 records instead of 1...` | o registro mudou ou sumiu no banco desde o `Open` | reabra e refaça a alteração |
| NUMERIC chega arredondado | cliente ou servidor anterior à `1.2` | atualize os dois, ou `RALLegacyWire` |
| `Invalid structure version` num servidor antigo | cliente 2.0 🚧 falando com servidor 1.x | `RALLegacyWire := True` no cliente, ou atualize o servidor |
| `Rolled back: another statement of the same request failed.` `2.0 🚧` | `AutoCommit` desligado ou a fila do cliente: outro comando falhou | o comando que falhou traz o erro de verdade |

Na 2.0 🚧 a recusa do SQL é 403 com o motivo, também na resposta de cada comando do
`applyupdates`; antes era 500 e, com o `HideErrorDetails` ligado por padrão, o motivo
não chegava.

## Veja também
- [Stored procedures](stored-procedures)
- [Segurança para produção](seguranca)
- [Desempenho](desempenho)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `DatabaseSQLDB`: cliente DBWare com TRALDBBufDataset (SQLDB) ([`Lazarus/LCL/DatabaseSQLDB`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/DatabaseSQLDB)).
