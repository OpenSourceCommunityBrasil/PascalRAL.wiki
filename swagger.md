[Home](home) \> Swagger e Postman
# Documentação automática: Swagger e Postman

> Desde a 1.0 · Nível: iniciante

**Em uma frase:** o `TRALSwaggerModule` gera uma página com todas as rotas do
servidor, onde dá para testar cada uma, e um arquivo para o Postman.

## Ligar

Coloque um `TRALSwaggerModule` (paleta **RAL - Modules**):

```pascal
RALSwaggerModule1.Server := Servidor;
RALSwaggerModule1.Title := 'API da Loja';
RALSwaggerModule1.SystemVersion := '1.0';
```

Abra `http://localhost:8000/swagger` no navegador.

| Endereço | O que é |
|---|---|
| `/swagger` | a página |
| `/swagger/swagger.json` | a descrição OpenAPI 3.0 (para outras ferramentas) |
| `/swagger/swagger.yaml` | a mesma descrição em YAML `2.0 🚧` |
| `/swagger/postman.json` | a coleção do Postman (com `PostmanTag := True`) |

## Propriedades

| Propriedade | O que faz |
|---|---|
| `Domain` | onde a página fica (padrão `/swagger`) |
| `Title`, `SystemVersion`, `SystemDescription` | título, versão e texto de apresentação |
| `EMail`, `License`, `TermsOfService` | dados de contato e licença |
| `ServersUrl` | endereços do servidor que a página oferece para testar, um por linha |
| `RequireAuth` | `True` (padrão na 2.0): a página e o JSON pedem o login do servidor; `False`: públicos, como na 1.x |
| `PostmanTag` | publica `/postman.json` |
| `SwaggerFile`, `PostmanFile` | grava os JSON nesses arquivos |
| `ShowCustomNames` | mostra o `Name` da rota |

## O que aparece

Cada rota, com o método, a descrição (o terceiro parâmetro de `CreateRoute`) e os
`InputParams` ([Rotas](rotas)). Descreva as rotas e os parâmetros para a página
ficar útil.

`2.0 🚧` Uma rota com `BodyClass` ou `ResponseClass` ([objetos no corpo](objetos)) traz o
esquema da classe em `components/schemas`, com as [regras de validação](validacao) como
restrições (`required`, `maxLength`, `pattern`...), e as respostas 400 e 422.

`2.0 🚧` Os [recursos REST sobre tabelas](dbware-recursos#documentação-no-swagger) também
aparecem, com o esquema do registro e do corpo lidos do catálogo do banco.

> [!NOTE]
> A página carrega o Swagger UI de um CDN (unpkg.com), com verificação de
> integridade: o navegador de quem abre precisa de internet.

## Vindo da 1.x

Na 1.x o Swagger era público por padrão. Na 2.0 ele pede o login do servidor
(`RequireAuth = True`); quem quer o comportamento antigo põe `RequireAuth := False`. Um
formulário salvo com `RequireAuth = True` não muda; um que deixou o `False` antigo (o
padrão, que não ia para o `.dfm`) passa a carregar `True`.

Duas rotas no mesmo caminho (`Server.Get('/x')` e `Server.Post('/x')`) saem num item de
caminho só, com os métodos das duas. O `postman.json` não traz mais `_exporter_id`.

## Veja também
- [Rotas e parâmetros](rotas)
- [Segurança para produção](seguranca): `RequireAuth` em produção

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `ApiExportExample`: OpenAPI e coleção Postman gravadas em arquivo ([`Delphi/Console/ApiExportExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ApiExportExample) e [`Lazarus/Console/ApiExportExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ApiExportExample)).
