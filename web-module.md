[Home](home) \> Servir site e arquivos
# Servir site e arquivos (TRALWebModule)

> Desde a 1.0 · cache, faixas e página índice: `1.2` · Nível: iniciante

**Em uma frase:** o `TRALWebModule` entrega os arquivos de uma pasta (HTML, CSS,
JS, imagens, PDF) pelo mesmo servidor da sua API.

## Ligar

Coloque um `TRALWebModule` (paleta **RAL - Modules**) e:

```pascal
RALWebModule1.Server := Servidor;
RALWebModule1.DocumentRoot := 'www';   // pasta "www" ao lado do executável
```

Com `www\index.html` e `www\css\site.css`, os endereços ficam
`http://localhost:8000/` e `http://localhost:8000/css/site.css`.

> [!WARNING]
> Desde a `1.2`, `DocumentRoot` vazio **não serve nada**. Antes servia a pasta do
> executável inteira, com `.ini`, certificados e banco. Se dependia disso,
> `UseApplicationPathAsRoot := True` traz o comportamento antigo (não recomendado).

## Propriedades

| Propriedade | Padrão | O que faz |
|---|---|---|
| `DocumentRoot` | vazio | a pasta servida. Relativa = ao lado do executável |
| `Domain` | vazio | prefixo: com `site`, os arquivos ficam em `/site/...`. Desde a `1.2` o módulo só responde dentro dele, e só serve arquivos da pasta do Domain: `/site/..\config.ini` (barra invertida, no Windows) não sobe para o resto da raiz |
| `IndexFile` `1.2` | `index.html` | o arquivo do endereço raiz |
| `BlockedExtensions` `1.2` | vazio | extensões nunca servidas, uma por linha (`ini`, `db`, `key`) |
| `FollowLinks` `1.2` | ligado | `False` recusa arquivos alcançados por atalho/link simbólico |
| `CacheControl` `1.2` | vazio | cache no navegador por extensão: `css=max-age=31536000`, `html=no-cache`, `*=...` |
| `ServePrecompressed` `1.2` | desligado | entrega `site.css.br` / `site.css.gz` prontos, se existirem; a cópia passa por `FollowLinks` e `MaxFileSize` como o próprio arquivo |
| `MaxFileSize` `1.2` | 0 (sem limite) | arquivo maior que isso é tratado como inexistente |
| `FileCacheTime` `1.2` | 0 | ms que o módulo lembra se um arquivo existe (menos disco, vê mudanças mais tarde) |
| `SessionTimeout` | 30 min (ms) | validade de uma sessão parada |
| `MaxSessions` | 100000 | sessões em memória ao mesmo tempo; no limite um navegador novo recebe 503 e ninguém perde a sua (ver [Sessões](sessoes)) |
| `Routes` | vazio | rotas suas dentro do módulo |

Sozinho, desde a `1.2`: `ETag` e `Last-Modified` (o navegador recebe **304** e não
baixa de novo), pedaços de arquivo (`Range`, para vídeo e downloads retomáveis),
`HEAD`, e o arquivo é lido do disco aos poucos em vez de inteiro na memória.

No Windows o módulo recusa os nomes de dispositivo em qualquer trecho do caminho e com
qualquer extensão: `CON`, `PRN`, `AUX`, `NUL`, `COM0`-`COM9`, `LPT0`-`LPT9`, `COM¹`-`COM³`,
`LPT¹`-`LPT³`, `CONIN$`, `CONOUT$` e `CLOCK$` (`NUL.tar.gz` também é `NUL`).

O arquivo é lido conforme sai, com memória constante em qualquer motor. No motor **Sagui**
`2.0 🚧` ele vai direto do disco para o socket (`sendfile` do sistema, sem TLS): num arquivo
de 2 GB no Linux o servidor gastou 0,11 s de CPU, contra 4,25 s lendo em pedaços.

## Sessões

Para guardar algo por visitante (carrinho, usuário logado numa página):

```pascal
procedure TForm1.Carrinho(ARequest: TRALRequest; AResponse: TRALResponse);
var
  vSessao: TRALWebSession;
begin
  vSessao := RALWebModule1.OpenSession(ARequest, AResponse); // acha ou cria (envia o cookie)
  if vSessao.Objects['carrinho'] = nil then
    vSessao.Objects['carrinho'] := TStringList.Create;      // a sessão libera ao expirar
  TStringList(vSessao.Objects['carrinho']).Add(ARequest.GetQuery('item'));
  AResponse.Answer(HTTP_OK, '{"ok":true}');
end;
```

`RALWebModule1.Session[ARequest]` só procura (devolve `nil` se não houver). O cookie
da sessão vai `HttpOnly`, `SameSite=Lax` e `Secure` sob HTTPS.

Na 2.0 🚧 a sessão também pode ficar num armazém compartilhado ou no cookie: ver [Sessões](sessoes).

## Erros comuns

| O que acontece | Causa | O que fazer |
|---|---|---|
| 404 em tudo | `DocumentRoot` vazio (`1.2`), ou pasta errada | aponte para a pasta certa |
| 404 num arquivo que existe | extensão em `BlockedExtensions`, `MaxFileSize`, ou fora do `Domain` | confira as três |
| o navegador mostra versão antiga | cache | `CacheControl` com `no-cache` para `html` |
| `.js` recusado pelo navegador (`nosniff`) | tipo MIME desconhecido | `AddMIMEType` (unit `RALMIMETypes`) |

## Veja também
- [Segurança para produção](seguranca)
- [Ler o pedido e responder](pedido-resposta)
- [Templates (Mustache)](templates) 🚧
- [Páginas e HTMX](paginas) 🚧 · [Sessões](sessoes) 🚧 · [Proteção CSRF](csrf) 🚧 · [Antivírus em uploads](uploads-antivirus) 🚧

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `WebExample`: arquivos estáticos (`TRALWebModule`) ([`Delphi/Console/WebExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/WebExample) e [`Lazarus/Console/WebExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/WebExample)).
