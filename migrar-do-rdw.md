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
  `ContentType` e `StatusCode` viram os de `AResponse`.
- **Cliente:** `TRESTClientPooler`, `TDWClientREST`, `TRESTDWIdClientREST` e `TRESTDWIdClientPooler`
  viram `TRALClient`.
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

## Sem equivalente no RAL

O migrador só aponta onde são usados; não há conversão: massive por registro (`OnMassive*`),
`BatchMove`, `BufferDB`, `ResponseTranslator`, webpascal (HTML com código em `TDWServerContext`),
drivers de banco além de FireDAC, Zeos e SQLDB, notificação de serviço, FCM, vídeo, LAMW e serviço
do sistema. Os tokens do RDW (`TRESTDWAuthToken`) deixam de valer: os clientes precisam logar de
novo.

## Veja também

- [Migrador de projetos](migrador)
- [Migrar para a 2.0](migrar-para-2.0)
