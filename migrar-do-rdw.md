[Home](home) \> [Atualizar de versão](atualizacao) \> [Migrador de projetos](migrador) \> Migrar do REST DataWare
# Migrar do REST DataWare (RDW) para o RAL 2.0 🚧

> [!IMPORTANT]
> **Em desenvolvimento (migrador 1.1.0, RAL 2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** o [migrador](migrador) tira o REST DataWare do seu projeto Delphi ou Lazarus,
põe no lugar os componentes do RAL 2.0 e diz, componente por componente, o que ele fez e o que
ainda falta você fazer.

**Você vai precisar:** do projeto (com controle de versão ou uma cópia) e do RAL 2.0 instalado
para compilar o resultado.

## Quais RDW ele reconhece

O migrador identifica o RDW por pistas (units, classes e pacotes), não por número de versão:

| geração | como é | exemplos |
|---|---|---|
| `1.4` | RDW 1.4.3 (GitHub) | `TRESTServicePooler`, `TDWServerEvents`, `TDWClientREST`, units `uRESTDWBase`, `uDW*` |
| `2.1` | RDW 2.1 (SourceForge, branch `dev`) | `TRESTDWIdServicePooler`, `TRESTDWServerEvents`, `TRESTDWIdClientREST`, units `uRESTDWBasic` |
| `restdw2ral` | projeto que usa a ponte RESTDW2RAL, sobre o RAL 1.2 ou 2.0 | `TRALRESTDWIndyServicePooler`, `TRALRESTDWModule`, `TRALRESTDWClientSQL`, units `RALRESTDW*` |

Um projeto que mistura gerações é migrado pela que tem mais pistas; rode de novo para a outra.

## Como usar

Pela janela, o migrador detecta o RDW sozinho e mostra a geração na página **Versões** (o destino
é sempre a 2.0). Pela linha de comando:

```
ralmigra detectar <pasta>                       mostra o framework e a geração detectados
ralmigra previa <pasta>                         mostra o que mudaria
ralmigra aplicar <pasta> --backup               grava a migração e o relatório
ralmigra aplicar <pasta> --origem=rdw --de=2.1  quando você quer escolher a geração
```

Depois: compile, leia o relatório `MIGRACAO-RAL-<de>-<para>.html` e faça os itens de "Precisa de
você". Pode rodar o migrador de novo à vontade: ele não mexe duas vezes na mesma coisa.

> [!IMPORTANT]
> Migre o servidor e os clientes juntos. Os eventos continuam nos mesmos endereços, mas os
> datasets remotos e os tokens passam a ser os do RAL.

## Units que ele cria no seu projeto

Para o seu código continuar igual onde o RDW e o RAL pensam diferente, o migrador escreve units
pequenas ao lado do `.dpr`/`.lpr`, só as que o projeto usa. Elas são suas: o comentário do topo
explica cada uma e diz como deixar de usá-la.

| unit | para quê |
|---|---|
| `RALMigRDW` | um DataModule novo por requisição, e as rotas que chamam os seus eventos |
| `RALMigRDWAuth` | login do servidor: `AuthenticationOptions`, `OnUserBasicAuth`, `OnGetToken`, `OnUserTokenAuth` |
| `RALMigRDWClientAuth` | login por token do cliente: `OnBeforeGetToken`, `BeginTime`, `EndTime`, `Secrets` |
| `RALMigRDWAddress` | `Host`, `Port`, `TypeRequest` e `UseSSL` do cliente, sobre o `BaseURL` |
| `RALMigRDWClient` | `Active`, `PoolerService`, `ApplyUpdates(vErro)`, `ExecSQL(vErro)`, `OpenJson`, cache massivo |
| `RALMigRDWDatabase` | os datasets remotos chegam à conexão de banco do DataModule |
| `RALMigRDWData` | o mesmo texto JSON do `LoadFromDataset` com `ToJSON` |
| `RALMigRDWJSON` | arquivo dentro do JSON (`TJSONValue`) e o `SendEvent` do cliente |
| `RALMigRDWFiles` | os arquivos da pasta `RootPath` |
| `RALMigRDWTLS` | o certificado do servidor |
| `RALMigRDWWeb` | o `Command` do servidor dentro de um módulo web (CGI, ISAPI, Apache) |
| `RALMigRest` | chamadas REST com a URL inteira (`Get`, `Post`, `Put`, `Patch`, `Delete`) |

## O que ele converte

### Projeto

Tira do `uses`, dos pacotes, dos caminhos de busca e dos `DEFINE` o que é do RDW e acrescenta os
pacotes do RAL que o código passa a usar. Num programa do Lazarus sem `cthreads`, acrescenta
`{$IFDEF UNIX}cthreads,{$ENDIF}` como primeira unit, porque o RAL usa threads.

### Servidor

| RDW | RAL 2.0 |
|---|---|
| `TRESTServicePooler`, `TRESTDWIdServicePooler`, ICS, HttpDef | `TRALIndyServer` |
| `TRESTDWServiceSynPooler` | `TRALSynopseServer` |
| `TRESTDWfpHttpServicePooler` | `TRALfpHttpServer` |
| `TRESTServiceCGI`, `TRESTDWShellService` | `TRALWebBrokerServer` (Delphi) ou `TRALWebModuleServer` (Lazarus) |

`ServicePort` vira `Port`, `CORS = True` vira um `TRALCORSPlugin`, o certificado passa por
`RDWTLS(Servidor)` e a pasta de arquivos por `RDWFiles(Servidor).RootPath`.

**Rotas.** A linha `Servidor.ServerMethodClass := TMeuDM` vira
`TMeuDM.LigarAoServidor(Servidor)`, um método que o migrador escreve no DataModule. Ele cria as
rotas dos eventos (`/evento` e `/Componente/evento`), o acesso ao banco e o login. Cada requisição
tem um DataModule próprio, como no RDW. Você não precisa criar rota nenhuma. Se nada no código
ligava o DataModule ao servidor, isso aparece no relatório.

**Eventos.** A assinatura vira `(ARequest: TRALRequest; AResponse: TRALResponse)`:

| no RDW | no RAL |
|---|---|
| `Params.ItemsString['x'].AsString` | `ARequest.Params.Get['x'].AsString` |
| `Params.ItemsString['x'].AsInteger := v` | `AResponse.Params.AddParam('x', IntToStr(v), rpkBODY)` |
| `Result := texto` | `AResponse.ResponseText := texto` |
| `Result.LoadFromFile(arq)` (contexto) | `AResponse.Answer(arq)` |
| JSON de dataset (`LoadFromDataset`, `ToJSON`) | o mesmo texto, por `RALMigRDWData` |

**Servidor dentro de um módulo web (CGI, ISAPI, Apache).** O seu `TWebModule` ou `TFPWebModule`
continua recebendo o pedido e chamando `Command(Request, Response, Handled)`. Veja
[IIS e Apache](iis-apache). Num CGI o programa começa de novo a cada pedido, então o login por
token precisa de uma chave escrita em `SignSecretKey`.

### Login no servidor

| RDW | RAL 2.0 |
|---|---|
| `rdwAOBasic` com usuário e senha no formulário | `TRALServerBasicAuth` com os mesmos dados |
| `OnUserBasicAuth` | continua decidindo quem entra |
| `rdwAOBearer`, `rdwAOToken`, `TRESTDWAuthToken` em `Authenticator` | `TRALServerJWTAuth` ligado ao servidor |
| `OnGetToken`, `OnUserTokenAuth`, `AuthOptions.GetToken`, `Secrets` | continuam no seu DataModule |
| tipo escolhido em execução | `RDWAuth(Servidor).AuthorizationOption := ...` |
| `NeedAuthorization = False` num evento | a rota fica fora da autenticação |

- Os tokens passam a ser JWT do RAL, no cabeçalho `Authorization: Bearer`. Os emitidos pelo RDW não
  valem mais.
- Sem um `TokenHash` seu (ou com o padrão do RDW, que todo mundo conhece), a chave é criada quando o
  servidor liga e os tokens valem até ele parar. Para mantê-los, ou dividi-los entre servidores,
  escreva um segredo seu em `SignSecretKey`.
- **Um servidor que pedia login nunca fica aberto.** Se havia token e nenhum `OnGetToken`, ele recusa
  todos os pedidos e o relatório avisa em **SEGURANÇA**.

### Cliente

`TRESTClientPooler`, `TDWClientREST`, `TRESTDWIdClientREST` e `TRESTDWIdClientPooler` viram
`TRALClient`, com o endereço no `BaseURL`.

- **Eventos:** `ClientEvents.SendEvent('evento', Params, Erro)` vira a chamada ao mesmo evento pelo
  `TRALClient`, e as leituras de `Params` depois do envio leem a resposta. O texto do erro continua
  indo para a sua variável.
- **Login:** usuário e senha viram um `TRALClientBasicAuth`; Bearer e Token viram um
  `TRALClientJWTAuth`, que pede o token sozinho antes do primeiro pedido e de novo quando ele vence.
  O `OnBeforeGetToken` continua preenchendo os dados, e a troca do tipo em execução
  (`SetLoginOptions`) também é convertida.
- **URL inteira na chamada** (`Cliente.Get('http://servidor:8082/rota?x=1', nil, False)`): passa pela
  unit `RALMigRest`. Com resposta 400 ou maior, a forma que devolve texto levanta `ERALMigRestHTTP`
  (o RDW levantava `EIdHTTPProtocolException`).

### Banco em três camadas

| RDW | RAL 2.0 |
|---|---|
| `TRESTDWPoolerDB` | `TRALDBModule`, criado por `RALMigRDWDatabase` |
| `TRESTDWDataBase`, `TRESTDWIdDatabase` | `TRALDBConnection` com um `TRALClient` |
| `TRESTDWClientSQL`, `TRESTDWMemTable`, `TDWMemtable` | `TRALDBFDMemTable` (Delphi) ou `TRALDBBufDataset` (Lazarus) |
| `TRESTDWTable`, `TRESTDWStoredProc`, `TRESTDWUpdateSQL` | os do RAL |
| `TDWMassiveCache` | continua, pela unit `RALMigRDWClient`: as alterações vão juntas, numa transação |

Mestre e detalhe, campos calculados, parâmetros e `ApplyUpdates` continuam. Os drivers são FireDAC,
Zeos e SQLdb, também quando vêm pelo driver nativo da 2.1 (`TRESTDWNativeDriver` com um
`TRESTDWNativeLinkFD`, `TRESTDWNativeLinkZeos` ou `TRESTDWNativeLinkSQLDB`).

#### O servidor migrado recusa o SQL do cliente até você liberar

No RDW o cliente mandava qualquer SQL e o servidor executava. No RAL o padrão é
[recusar](dbware), e o projeto migrado segue o padrão do RAL: `AllowAnySQL` e as stored
procedures (`ProcOptions.Enabled`) ficam **desligados**. Os datasets remotos recebem
**HTTP 403** até você dizer o que o servidor aceita. O relatório traz um item para cada pooler.

Escreva a regra no DataModule do servidor e passe-a a `RALMigRDWDatabaseLink`, no método
`CriarRotas...` que o migrador criou:

```pascal
// no uses: RALRequest, RALTypes
class procedure TDM.ValidarSQL(ASender: TObject; ARequest: TRALRequest;
  const ASQL: StringRAL; var AAllow: Boolean);
begin
  // só os comandos que os seus clientes mandam
  AAllow := (ASQL = 'select * from CLIENTES') or (ASQL = 'select * from PEDIDOS');
end;

class procedure TDM.CriarRotasPooler(AServidor: TRALServer; const APrefixos: string);
begin
  RALMigRDWDatabaseLink(AServidor, Self, 'Pooler', 'Conexao', 'FireDAC', APrefixos, ValidarSQL);
end;
```

No Lazarus em modo ObjFPC, escreva `@ValidarSQL`.

- A regra também recebe os `INSERT`, `UPDATE` e `DELETE` do `ApplyUpdates`.
- Se os clientes chamam stored procedures, passe um `OnValidateProc` como último parâmetro. Ele
  abre a rota delas e aprova chamada por chamada.
- Conferir só o começo do comando não basta: um `select` também lê a tabela de senhas.
- Mantenha o login do servidor ligado ([autenticação](autenticacao)), use HTTPS e conecte com um
  usuário do banco que só tenha as permissões de que o sistema precisa.

> [!WARNING]
> **A ponte RESTDW2RAL é a exceção.** Ela é intermediária entre o RDW e o RAL e existe para o
> projeto continuar funcionando durante a migração, por isso o `TRALRESTDWPoolerDB` da 2.0 vem
> com `AllowAnySQL` **ligado**. Quem passa pelo login executa tudo o que o usuário do banco puder,
> inclusive `DROP TABLE`; num servidor sem login, isso vale para qualquer um que alcance a porta.
> Desligue com `AllowAnySQL := False` e aprove os comandos no `OnValidateSQL` do `TRALDBModule`.

## Projetos que já usam o RESTDW2RAL

O [RESTDW2RAL](lista-plugins) mantém os nomes do RDW em cima do RAL. O migrador tira também essa
camada, e o projeto passa a usar só o RAL 2.0. Ele reconhece tanto o projeto que o conversor gerou
quanto o que você escreveu com os componentes `TRALRESTDW*`. Se o projeto ainda está no RAL 1.2, as
mudanças da 1.2 para a 2.0 entram na mesma migração.

| RESTDW2RAL | RAL 2.0 |
|---|---|
| `TRALRESTDWIndyServicePooler` | `TRALIndyServer` com os plugins que as propriedades pediam |
| `TRALRESTDWModule` com `ClassModule = 'TMeuDM'` | `TMeuDM.LigarAoServidor(Servidor, '/dominio')` |
| `TRALRESTDWServerEvents` (`OnReplyEvent`, `OnAuthRequest`, `OnCreate`) | rotas do RAL, nos mesmos endereços |
| `TRALRESTDWClientEvents.SendEvent` | a chamada à rota pelo `TRALClient` |
| `TRALRESTDWClientSQL` | `TRALDBFDMemTable` (Delphi) ou `TRALDBBufDataset` (Lazarus) |
| `SortFields`, `SortOrder`, `CacheUpdateRecords`, `MasterFields`, `RefreshData`, `LastError` | continuam, pela unit `RALMigRDWClient` |

O que muda de comportamento, e o relatório avisa:

- **O servidor passa a recusar o SQL do cliente (HTTP 403).** O `TRALRESTDWPoolerDB` vinha com
  `AllowAnySQL` ligado; no RAL o padrão é desligado. Veja
  [como liberar](#o-servidor-migrado-recusa-o-sql-do-cliente-até-você-liberar). Se o projeto usa um
  `TRALDBModule` direto, a regra vai no `OnValidateSQL` dele.
- **`SendEvent` recusado responde `False`.** No RESTDW2RAL ele respondia `True` mesmo com 401, 404 ou
  500, e o texto do erro vinha no resultado. Agora o texto vem no parâmetro de erro.

`GetServerEvents` e `FetchEvents`, que perguntam ao servidor quais eventos ele tem, não têm par no
RAL: o método que os usa fica desativado e aparece no relatório.

## Código que ficou desativado (`RALMIG_RDW`)

O que o migrador não consegue converter com certeza ele não adivinha. O trecho original fica dentro
de `{$IFDEF RALMIG_RDW}` ... `{$ENDIF}`, fora da compilação mas visível, e vira um item do relatório
com o motivo.

- Se só uma instrução não tem par (`WelcomeMessage`, `AccessTag`...), só ela é desativada e o resto do
  método continua.
- Uma função local que usa tipos do RDW e que ninguém chama é desativada sozinha; o método em volta
  continua ativo.
- Se o método inteiro depende do RDW, um método vazio com a mesma assinatura fica no lugar.

> [!WARNING]
> Um método vazio compila, mas não faz nada. Leia os itens do relatório antes de pôr em produção.

## Sem equivalente no RAL

O migrador só mostra onde são usados:

- massive por registro (`OnMassive*`), `BatchMove`, `BufferDB` e `ResponseTranslator`;
- `AccessTag`, `WelcomeMessage`, `CriptOptions`, `FailOver` e os eventos de status da conexão;
- a lista de poolers de um servidor (`GetRestPoolers`, `PoolerList`);
- webpascal (HTML montado por `TDWContextRules` num `TDWServerContext`);
- drivers de banco além de FireDAC, Zeos e SQLdb;
- notificação de serviço, FCM, vídeo e LAMW.

## Erros comuns

| sintoma | causa |
|---|---|
| os datasets remotos recebem 403 depois da migração | falta dizer que SQL o servidor aceita: veja [Banco em três camadas](#banco-em-três-camadas) |
| todo pedido responde 401 ou 500 depois da migração | havia token e nenhum `OnGetToken`: veja **SEGURANÇA** no relatório |
| no CGI o token dado num pedido é recusado no seguinte | falta a chave em `SignSecretKey` |
| o cliente RDW antigo não abre os datasets no servidor migrado | o formato dos datasets é o do RAL: migre o cliente também |
| dois pedidos ao mesmo tempo falham ou trocam dados | o DataModule usa a variável global (`DM.Query1`) em vez da própria instância; tire o `DM.` |
| no Linux, "This binary has no thread support compiled in" | `cthreads` tem de ser a primeira unit do programa |

## Veja também

- [Migrador de projetos](migrador)
- [Migrar para a 2.0](migrar-para-2.0)
- [IIS, Apache e módulo web](iis-apache)
- Exemplos: `Migracao/RDW`, `Migracao/RDW-cliente` e `Migracao/RESTDW2RAL`, com o projeto antes e depois, em
  [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`
