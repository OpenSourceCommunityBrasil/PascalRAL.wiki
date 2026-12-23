[Home](home) \> [Colocar no ar](producao) \> IIS e Apache 🚧
# Dentro do IIS (ISAPI) e do Apache (módulo)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · ISAPI: Delphi XE em diante · Apache 2.4: Delphi (com `Web.HTTPD24Impl`)
> e Lazarus/FPC 3.2 em diante · Nível: intermediário

**Em uma frase:** o `TRALWebBrokerServer` vive dentro de uma DLL que o IIS ou o Apache
carregam uma vez; o servidor RAL fica ativo enquanto ela estiver carregada.

**Você vai precisar:** o pacote `WebBrokerRAL` (no Delphi ele usa o WebBroker, pacote
`inet`; no Lazarus, o fcl-web).

## ISAPI (Delphi)

```pascal
library minhaapi;

uses
  Winapi.ActiveX, System.Win.ComObj, Web.WebBroker, Web.Win.ISAPIApp,
  Web.Win.ISAPIThreadPool, RALWebBrokerServer, uRotas;

exports
  GetExtensionVersion, HttpExtensionProc, TerminateExtension;

begin
  CoInitFlags := COINIT_MULTITHREADED;
  Application.Initialize;
  Application.WebModuleClass := TRALWebBrokerModule;
  Servidor := TRALWebBrokerServer.Create(nil);
  MontarRotas(Servidor);
  Servidor.Active := True;    // os plugins ligam aqui, uma vez
  Application.Run;
end.
```

No IIS: *ISAPI and CGI Restrictions* libera a DLL e um *Handler Mapping* `ISAPI-dll`
a executa. A rota é o que vem depois do nome da DLL: `/api/minhaapi.dll/clientes`
chega como `/clientes`.

## Apache 2.4 (Delphi)

```pascal
library mod_minhaapi;

uses
  Web.WebBroker, Web.ApacheApp, Web.HTTPD24Impl, RALWebBrokerServer, uRotas;

var
  GModuleData: TApacheModuleData;

exports
  GModuleData name 'minhaapi_module';

begin
  Web.ApacheApp.InitApplication(@GModuleData);
  Application.Initialize;
  Application.WebModuleClass := TRALWebBrokerModule;
  ... (servidor como acima)
  Application.Run;
end.
```

```apache
LoadModule minhaapi_module modules/mod_minhaapi.dll
<Location /api>
  SetHandler mod_minhaapi-handler
</Location>
```

Antes do Delphi 13 o Apache não entrega a lista de cabeçalhos: o RAL lê os usuais
(`Authorization`, `Cookie`, `Accept-*`, `X-Forwarded-*`...); outros, ponha os nomes em
`ExtraHeaders`.

## Apache 2.4 (Lazarus)

```pascal
library ralapache;
{$MODE OBJFPC}{$H+}
uses cthreads, httpd24, RALWebBrokerServer, uRotas;

var
  ral_module: module; public name 'ral_module';
exports
  ral_module name 'ral_module';

begin
  Servidor := TRALWebBrokerServer.Create(nil);
  MontarRotas(Servidor);
  Servidor.Active := True;
  RALApacheStart(ral_module, 'ral_module', 'ral-handler');
end.
```

No Linux compile com código relocável (`-Cg`). No httpd.conf, `LoadModule ral_module
/caminho/libralapache.so` e `SetHandler ral-handler`.

## Dentro de um módulo web seu (CGI, ISAPI, fcl-web)

Quando o programa já tem um módulo web que recebe os pedidos, o servidor do RAL só
precisa respondê-los: crie o componente, monte as rotas e entregue cada pedido com
`HandleWebRequest`. No Delphi é o mesmo `TRALWebBrokerServer`, numa action do seu
`TWebModule`; no Lazarus é o `TRALWebModuleServer` (unit `RALWebModuleServer`), que não
pede a biblioteca do Apache.

```pascal
// Delphi: OnAction da action padrão do TWebModule
procedure TWM.WMDefaultAction(Sender: TObject; Request: TWebRequest;
  Response: TWebResponse; var Handled: Boolean);
begin
  Servidor.HandleWebRequest(Request, Response);
  Handled := True;
end;

// Lazarus: OnRequest do TFPWebModule
procedure TWM.DataModuleRequest(Sender: TObject; ARequest: TRequest;
  AResponse: TResponse; var Handled: Boolean);
begin
  Servidor.HandleWebRequest(ARequest, AResponse);
  Handled := True;
end;
```

- Serve num CGI, num programa com o servidor HTTP do fcl-web ou num módulo do Apache.
- Num CGI o programa começa de novo a cada pedido: nada que fica na memória chega ao
  seguinte. Com `TRALServerJWTAuth`, escreva `SignSecretKey`.
- No Linux, `cthreads` tem de ser a primeira unit do programa.
- Um CGI sem módulo web próprio usa o `TRALCGIServer`.

## Erros comuns

| sintoma | causa |
|---|---|
| 503 "no active TRALWebBrokerServer" | o servidor não foi ativado no bloco principal da DLL |
| corpo de POST cortado | um WebBroker antigo; atualize para o RAL 2.0 (lê o resto com `ReadClient`) |
| cabeçalho próprio não chega (Apache, Delphi < 13) | acrescente o nome em `ExtraHeaders` |

## Veja também

- [FastCGI](fastcgi)
- [Serviço e daemon](servico)
- Exemplos: `ISAPIExample` (Delphi), `ApacheExample` e `WebModuleExample` (Lazarus)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `CGI`: aplicação CGI ([`Delphi/VCL/CGI`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/VCL/CGI) e [`Lazarus/LCL/CGI_Module`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/LCL/CGI_Module)).
