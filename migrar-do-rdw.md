[Home](home) \> [Atualizar de versão](atualizacao) \> [Migrador de projetos](migrador) \> Migrar do REST DataWare
# Migrar do REST DataWare (RDW) para o RAL 2.0 🚧

> [!IMPORTANT]
> **Em desenvolvimento (migrador 1.1.0, RAL 2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: intermediário

**Em uma frase:** o [migrador](migrador) tira o REST DataWare do seu projeto Delphi ou Lazarus e
deixa no lugar os componentes nativos do RAL 2.0, dizendo no fim, componente por componente, o que
ele ajustou e o que ainda falta você fazer.

**Você vai precisar:** o projeto (de preferência com controle de versão ou uma cópia) e o RAL 2.0
instalado para compilar o resultado.

## Quais RDW ele reconhece

O migrador identifica a geração do RDW por pistas (units, classes e pacotes), não por número de
versão, porque o RDW não tem versionamento semântico:

| geração | como é | exemplos |
|---|---|---|
| `1.4` | RDW 1.4.3 (GitHub) | `TRESTServicePooler`, `TDWServerEvents`, `TDWClientREST`, units `uRESTDWBase`, `uDW*` |
| `2.1` | RDW 2.1 (SourceForge, branch `dev`) | `TRESTDWIdServicePooler`, `TRESTDWServerEvents`, `TRESTDWIdClientREST`, units `uRESTDWBasic` |
| `restdw2ral` | projeto já convertido pela ponte RESTDW2RAL | `TRALRESTDWIndyServicePooler`, units `RALRESTDW*` |

Um projeto que mistura gerações é migrado pela que tem mais pistas; rode o migrador de novo para
a outra.

## Como usar

Pela janela, o migrador detecta o RDW sozinho e mostra a geração na página **Versões** (o destino é
sempre a 2.0). Pela linha de comando:

```
ralmigra detectar <pasta>                       mostra o framework e a geração detectados
ralmigra previa <pasta>                         mostra o que mudaria
ralmigra aplicar <pasta> --backup               grava a migração e o relatório
ralmigra aplicar <pasta> --origem=rdw --de=2.1  quando você quer escolher a geração
```

## O que ele converte

- **Projeto:** tira do `uses`, do `requires`/`contains`, do `DCC_UsePackage`, do `RequiredPackages`,
  dos caminhos de busca e dos `DEFINE` o que é do RDW.
- **Servidor:** `TRESTServicePooler`, `TRESTDWIdServicePooler`, ICS e HttpDef viram `TRALIndyServer`;
  Synopse vira `TRALSynopseServer`, fpHttp vira `TRALfpHttpServer`, CGI vira `TRALCGIServer`. A
  porta e a raiz passam (`ServicePort` → `Port`, `RootPath` → `PathBase`). `CORS = True` vira um
  `TRALCORSPlugin` com `AllowOrigin = '*'`, que é o que o RDW mandava.
- **Autenticação e certificado (2.1):** `TRESTDWAuthBasic`, `TRESTDWAuthToken`, `TRESTDWAuthOAuth` e
  `TRESTDWSelfSigned` viram os plugins `TRALServerBasicAuth`, `TRALServerJWTAuth`,
  `TRALServerOAuth2` e `TRALSelfSignedPlugin`; ligue cada um ao servidor (`Server`).
- **Eventos do servidor:** o `TDWServerEvents`/`TRESTDWServerEvents` sai do formulário e cada evento
  vira uma rota (`CreateRoute`) com o mesmo nome e o mesmo handler, num método `CriarRotas<Nome>`
  que o migrador acrescenta ao DataModule. Você chama esse método passando o servidor RAL.
- **Corpo dos handlers:** a assinatura `(var Params: TRESTDWParams; var Result: string)` e as variantes
  viram `(ARequest: TRALRequest; AResponse: TRALResponse)`. Dentro: `Params.ItemsString['x'].AsString`
  vira `ARequest.Params.Get['x'].AsString` (também `AsInteger`, `AsBoolean`, `AsStream`; `AsFloat`
  vira `AsDouble`), `Result := ...` e `Result.Text := ...` viram `AResponse.ResponseText :=`, e
  `ContentType` e `StatusCode` viram os de `AResponse`. Atribuir a um parâmetro de resposta
  (`Params.ItemsString['x'].AsString := v`, também `AsInteger`, `AsBoolean`, `AsFloat`, `AsDateTime`)
  vira `AResponse.Params.AddParam('x', v)`, com o valor convertido para texto (`IntToStr`,
  `FormatDateTime` em ISO 8601 etc.), porque o parâmetro do RAL guarda texto; `AsDateTime` na leitura e
  o teste `Params.ItemsString['x'] <> nil` também são convertidos. O que fica desativado: `Params` ou
  `Result` passados a outra rotina, `DataMode`/`JsonMode`, os tipos JSON do RDW (`TJSONValue`) e o
  `Result` como `TMemoryStream`.
- **Cliente:** `TRESTClientPooler`, `TDWClientREST`, `TRESTDWIdClientREST` e `TRESTDWIdClientPooler`
  viram `TRALClient`. O endereço do RDW (`Host`, `Port`, `UseSSL`, `PoolerService`, `PoolerURL`) vira
  o `BaseURL` (`http://servidor:porta`); ao lado de uma conexão de banco o migrador cria o
  `TRALClient` e liga o `Client` da conexão.
- **O DataModule:** o ancestral `TServerMethodDataModule` (ou `TRALRESTDWDataModule`) vira
  `TDataModule`, e as propriedades que só ele tinha saem. A linha `ServerMethodClass := ...` sai
  (o RAL não liga o DataModule pela classe: você o cria e chama `CriarRotas<Nome>`).
- **Dados:** `TRESTDWTable` e `TRESTDWStoredProc` viram os do RAL; `TRESTDWMemTable`/`TDWMemtable`
  viram `TRALDBFDMemTable` (Delphi) ou `TRALDBBufDataset` (Lazarus), e os campos persistentes
  (`TStringFieldRESTDW`, `TRESTDWNumericField`) passam a `TStringField` e `TFloatField`.
- **Pacotes do projeto:** o migrador acrescenta os pacotes do RAL que o código passa a usar
  (`pascalral`, `indyral`, banco, autenticação...) e `LCL` num projeto Lazarus, que antes vinha
  junto do pacote do RDW.
- **Banco em 3 camadas:** `TRESTDWPoolerDB` → `TRALDBModule`; `TRESTDWDataBase`/`TRESTDWIdDatabase` →
  `TRALDBConnection`; `TRESTDWClientSQL` → `TRALDBFDMemTable` (Delphi) ou `TRALDBBufDataset`
  (Lazarus); `TRESTDWUpdateSQL` → `TRALDBUpdateSQL`.

## O que sobra para você

Cada coisa que ele não resolve entra no relatório (`MIGRACAO-RAL-<de>-<para>.html`) com arquivo,
linha e o que fazer:

- propriedades do RDW que o componente do RAL não tem (a URL e a porta do pooler passam para um
  `TRALClient` que você cria e liga à conexão; proxy, `StrsTrim`, eventos de `OnWork`...);
- nos handlers, o que não dá para provar (`RequestType`, `RequestHeader`, `Result.Add`, outros usos
  de `Params`);
- parâmetros declarados, modo JSON e autorização dos eventos (a rota do RAL não tem);
- chamar `CriarRotas<Nome>` com o servidor, e ligar plugins e módulos ao servidor.

## Código que o RAL não consegue ler (`RALMIG_RDW`)

O objetivo é o projeto migrado **compilar**. Um método que usa algo do RDW que o RAL não tem
(`TJSONValue`, `TDWParams` fora dos padrões que o migrador prova, `ApplyUpdates` do RDW, o
`TRESTDWClientEvents`...) não é adivinhado: o migrador deixa o corpo original dentro de
`{$IFDEF RALMIG_RDW}` ... `{$ENDIF}` (esse símbolo nunca é definido, então o código fica de fora da
compilação, mas continua lá para você ler) e, quando o método é de um evento, uma rota ou um
`OnClick`, coloca no lugar um esqueleto com a mesma assinatura, já no formato do RAL e vazio. Cada
um entra no relatório como **fazer à mão**. O mesmo vale para campos declarados com um tipo do RDW e
para tudo o que usa um componente que o migrador tirou do formulário por não ter equivalente.
Rode de novo o migrador à vontade: ele não desativa o mesmo método duas vezes.

Para ver como fica, o repositório de exemplos tem `Migracao/RDW` com um servidor RDW 1.4 antes e
depois, e o orquestrador, a suíte `migracaordw`.

## Sem equivalente no RAL

O migrador só aponta onde são usados; não há conversão: massive por registro (`OnMassive*`),
`BatchMove`, `BufferDB`, `ResponseTranslator`, webpascal (HTML com código em `TDWServerContext`),
drivers de banco além de FireDAC, Zeos e SQLDB, notificação de serviço, FCM, vídeo, LAMW e serviço
do sistema. Os tokens do RDW (`TRESTDWAuthToken`) deixam de valer: os clientes precisam logar de
novo.

## Veja também

- [Migrador de projetos](migrador)
- [Migrar para a 2.0](migrar-para-2.0)

### Só a instrução afetada é desativada

Quando um método do RDW mexe numa propriedade que a RAL não tem (`WelcomeMessage`, `AccessTag`, `DataCompression`, `AuthenticationOptions`...) mas o resto do método tem equivalente, o migrador desativa **só aquela atribuição** (entre `{$IFDEF RALMIG_RDW}` e `{$ENDIF}`) e deixa o resto do método ativo, com um item "para fazer à mão" por instrução. Isso só vale para uma atribuição isolada (ou um `if ... then X := a else X := b` de atribuições) cujo valor não é lido depois no método; se for lido, ou se o método usa outra coisa sem equivalente, o método inteiro é desativado.

`Host`, `Port` e `TypeRequest` do cliente (`TRALClient`), atribuídos no mesmo método, viram uma só linha `Cliente.BaseURL.Text := 'http(s)://' + Host + ':' + IntToStr(Port);`; o `if ... then TypeRequest := trHttps else trHttp` vira a escolha entre `https://` e `http://`.

### Eventos do cliente (`SendEvent`)

Um método do cliente que chama `ClientEvents.SendEvent('rota', Params, Erro, ...)` vira chamadas do `TRALClient`: `CreateDWParams` vira `Cliente.Request.Params.ClearParams(rpkBODY)`, cada `Params.ItemsString['x'].AsString := v` vira `Cliente.Request.Params.AddParam('x', v, rpkBODY)`, o `SendEvent` vira `Cliente.Post('rota', vRALResposta)` (com `Erro` preenchido a partir de `TransportError` e `StatusCode`, e o texto da resposta em `ResponseText`), e as leituras depois do envio viram `vRALResposta.Params.Get['x']`. A resposta é liberada num `try/finally` que o migrador acrescenta ao método. O envio sem espera (`..., True`) vira `Cliente.Post('rota')`, sem resposta. A conversão é tudo ou nada por método: se o método usa o `Params`, o `ClientEvents` ou o verbo de um jeito que não tem par exato (`seGET`, `seDELETE`, o parâmetro lido antes do envio), o método continua desativado e o relatório diz qual uso impediu.

Os parâmetros viajam no corpo (`rpkBODY`); com o tipo padrão do `AddParam` eles não são enviados.

### Autenticação Basic do cliente

`AuthenticationOptions.AuthorizationOption = rdwAOBasic` (com `Username` e `Password`) em um cliente ou uma conexão de banco vira um `TRALClientBasicAuth` no formulário, ligado por `Authentication`; o campo é declarado na classe do formulário. Bearer e Token não têm par exato (o fluxo de token do RDW e o JWT da RAL são protocolos diferentes) e continuam como item para você.

### Constante de versão

`RESTDWVersao`/`DWVERSAO` viram `RALVERSION` (e `RALConsts` entra no `uses`); é a versão da RAL, não a do RDW.

### `Result` como `TMemoryStream` e o JSON do dataset em modo puro

- Em handlers de contexto (`Result: TMemoryStream`): `Result.LoadFromFile(arq)` vira `AResponse.Answer(arq)` (a resposta leva o arquivo e o tipo sai da extensão), `Result.Position := 0` some e `TRALRESTDWMIMEType.GetMIMEType(arq)` vira `TRALMIMEType.GetInstance.GetMIMEType(arq)`. Outros usos do `Result` (por exemplo `CopyFrom` de um stream montado à mão) mantêm o método desativado.
- Um objeto JSON do RDW (`TJSONValue`, `TRESTDWJSONParam`) que só preenche o JSON de um dataset em **modo puro** (`jmPureJSON`/`dmRAW`, `EncodedValue = False`, com formato de data) e o lê com `ToJson` vira um `TRALStorageJSON_RAW`: o mesmo array de registros, as datas pelo mesmo formato (`FormatOptions.CustomDateTimeFormat`), nulos como `null`. O texto não é idêntico byte a byte (o RDW escreve `"ID": 1`, com espaço depois dos dois-pontos; o RAL escreve `"ID":1`), mas um cliente de terceiros que lê JSON recebe o mesmo conteúdo. Sem formato de data na chamada, o RDW escreve a data como texto com o tempo Unix e o RAL escreveria número: o método fica desativado. Em campos só de data (`ftDate`), o RDW corta a parte da hora do formato e o RAL aplica o formato inteiro.

### Autenticação do servidor: nunca fica aberta

O servidor RAL sem plugin de autenticação aceita qualquer pedido, então o migrador não deixa um servidor RDW autenticado virar um servidor aberto:

- `rdwAOBasic` vira um `TRALServerBasicAuth` ligado ao servidor, com o mesmo usuário e senha.
- `rdwAOBearer` e `rdwAOToken`, ou um tipo escolhido só no código (`Servidor.AuthenticationOptions.AuthorizationOption := ...` sem plugin no formulário), viram um `TRALServerJWTAuth` **sem chave de assinatura e sem eventos**. O HMAC recusa chave vazia e todo pedido responde 500, inclusive um token com HMAC válido calculado com a chave vazia e a rota de emissão de token. O relatório lista isso como item de **segurança** em "Precisa de você": defina `SignSecretKey`, `OnGetToken` e `OnValidate` (a validação original fica no código desativado) para liberar o servidor.
- Os eventos de `TDWServerEvents` ficam com a autenticação do servidor; só os que eram públicos no RDW (`NeedAuthorization = False`) ganham `.SkipAuth([amALL])` na rota criada.

### Escolha de autenticação do cliente em tempo de execução

Um método do tipo `SetLoginOptions` (um `Case`/`if` sobre `AuthorizationOption`) é convertido no que tem par: `rdwAONone` vira `Client.Authentication := nil`; `rdwAOBasic` cria o `TRALClientBasicAuth` quando falta, e o cast `TRDWAuthOptionBasic(...OptionParams).Username/Password` passa a falar com ele; copiar a opção de um cliente para outro copia a `Authentication`. Bearer e Token não têm par (o RAL obtém o token pelo login, não por um token digitado): quem os escolhe passa a deixar o cliente sem credencial, o ramo que preenche o token fica entre `{$IFDEF RALMIG_RDW}` e aparece no relatório.

### JSON de dataset do RDW sem modo nomeado (DBWare)

Um handler que preenche um `TJSONValue`/`TRESTDWJSONParam` com `LoadFromDataset(nome, dataset, codificado)` (sem `JsonMode`) e devolve `ToJSON` passa a gravar o documento DBWare da RAL (`TRALStorageJSON_DBWare.SaveToStream` num `TMemoryStream` que vira a resposta). Um cliente RAL lê o mesmo documento com `TRALStorageJSON_DBWare.LoadFromStream`. O documento **não é o do RDW**: só serve a quem lê com a RAL.

### O que continua desativado por decisão

O relatório diz, para cada método desativado, o que impediu a conversão (`... porque usa X, que não tem equivalente no RAL`). Os motivos que sobram nos demos do RDW:

- **JSON de dataset em modo escolhido pelo pedido** (`Params.DataMode`, `dJsonMode`, `JsonMode := Params.JsonMode`): o pedido da RAL não carrega o modo; o handler fica desativado. Escolha o armazenamento (`TRALStorageJSON_RAW` ou `TRALStorageJSON_DBWare`) na rota.
- **`Params` do RDW lido por mais de um caminho** e **`Result` como `TMemoryStream`**: sem equivalente exato fora dos handlers que o migrador já reescreve.
- **Bearer/Token** (`rdwAOBearer`, `rdwAOToken`, `GetAuthOption`, `OptionParams`, os eventos `GetToken`/`UserTokenAuth` do servidor): o RDW escolhe o tipo de autenticação em tempo de execução e valida o token num evento com a assinatura dele; a RAL tem um plugin por tipo (`TRALClientJWTAuth`/`TRALServerJWTAuth`, com `OnGetToken` e `OnValidate` de outra assinatura). Os tokens emitidos pelo RDW deixam de valer. Ligue o plugin certo no formulário e reescreva os eventos.
- **Massive, BatchMove, BufferDB** e a configuração do pooler (`TConnectionDefs`, `TWorkMode`, `TRESTDWConnectionServer`): lacunas do RDW que a RAL não porta (ver `notas/IDEIAS_FUTURAS_RDW.md`).
- **`CriptOptions`**, **`FailOver`**, eventos de status do componente do RDW.


## Chamadas REST com URL completa

O cliente REST do RDW recebe a URL inteira a cada chamada (`Cliente.Get('http://servidor:8082/rota?x=1', nil, False)`); o `TRALClient` recebe uma rota que se soma ao `BaseURL`. O migrador converte as chamadas `Get`, `Post`, `Put`, `Patch` e `Delete` mais comuns para funções da unit `RALMigRest`, que ele escreve ao lado do projeto e lista no `.dpr`/`.lpr`. A unit separa a URL em base (esquema, host e porta) e rota, reenvia a query string e os cabeçalhos, chama o `TRALClient` e devolve o que a chamada original devolvia: o corpo como texto (`Get` com texto) ou o código de status e o corpo no stream. Com resposta de 400 ou mais, a forma de texto levanta `ERALMigRestHTTP` (o RDW levantava `EIdHTTPProtocolException`), com `Code` e `Body`; as formas com stream devolvem o código. O `BaseURL` e a requisição do cliente voltam ao que eram no fim de cada chamada, e os eventos `OnBeforeGet` e `OnAfterRequest` do cliente antigo não são chamados. Chamadas com lista de strings no corpo, parâmetros ou arquivo continuam desativadas, com aviso no relatório. Quando você reescrever a chamada com o `TRALClient` (`BaseURL` mais rota), pode apagar a unit.
