[Home](home) \> [HTTPS](https) \> Certificado automático
# Certificado automático (TRALSelfSignedPlugin)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

**Em uma frase:** um plugin que cria um certificado autoassinado, serve o HTTPS
pela camada TLS do próprio RAL (a mesma em todos os motores) e renova antes de vencer.

**Você vai precisar:** RAL 2.0 e o OpenSSL do `RALNetPackage` (para servir; nada de
comando `openssl` para gerar). O `SSL` do motor **não é lido**: o HTTPS é do plugin.

## Em 3 linhas

```pascal
uses RALSelfSigned;

RALSelfSignedPlugin1.Server := Servidor;      // ou Servidor.AddPlugin(...)
Servidor.Active := True;                      // já sobe em https
ShowMessage(RALSelfSignedPlugin1.Fingerprint); // o que o cliente vai fixar
```

No cliente, aceite esse certificado pela impressão digital: `Cliente.SSL.Pins.Add(...)`
([HTTPS no cliente](https-cliente-ral)).

## O que ele faz ao ligar o servidor

| O servidor tem | O plugin |
|---|---|
| outro [plugin TLS](plugin-tls) da aplicação | **não mexe** (`State = sssExternal`) |
| nada | usa os arquivos da pasta `Folder` se estão bons (novos se vencidos ou perto de vencer, mesmo nome), senão cria; serve por um plugin TLS próprio que ele liga ao servidor |
| `smHttpSys` | entrega o certificado ao motor, que o liga no repositório do Windows |
| motor sem HTTPS (CGI, UniGUI) | nada (`State = sssUnsupported`) |

Com o plugin desligado (`Enabled := False`) o servidor atende só http.

Com o servidor rodando, uma thread confere a cada `CheckInterval` e renova
`RenewBeforeDays` antes de vencer, **sem parar o servidor** (no Sagui as conexões
abertas caem na troca).

O `.key` e o `.pfx` guardam a chave privada e já nascem legíveis só pelo dono: `0600` no
Linux e afins (uma pasta criada para eles, `0700`), e no Windows uma lista de acesso só
com o dono e o SYSTEM.

## Propriedades

| Propriedade | Padrão | O que é |
|---|---|---|
| `HostNames` | `localhost`, `127.0.0.1`, `::1` e o nome da máquina | nomes e IPs pelos quais os clientes acessam, um por linha. **Ponha o IP da rede** |
| `ValidDays` | 365 | validade |
| `RenewBeforeDays` | 30 | quantos dias antes renovar |
| `AutoRenew` / `CheckInterval` | ligado / 3600 s | renovação automática |
| `Folder` | `%LOCALAPPDATA%\PascalRAL\certs` (Linux: `~/.config/pascalral/certs`) | onde ficam os arquivos. **Não** ponha ao lado do .exe se servir arquivos |
| `FileName` | `ralselfsigned-<porta>` | nome dos `.crt`, `.key` e `.pfx` |
| `KeyBits` | 2048 | tamanho da chave RSA |

## A renovação muda a impressão digital

Um cliente que fixou a impressão antiga recusa a nova. O evento
`OnCertificateRenewed(Antiga, Nova)` avisa; e `SSL.Pins` aceita várias linhas para
o mesmo servidor: distribua a nova junto com a antiga enquanto os clientes se
atualizam. Os 30 dias de `RenewBeforeDays` são essa janela.

Exportar para um arquivo (SHA-256, SHA-1, validade):

```pascal
RALSelfSignedPlugin1.ExportFingerprint('C:\compartilhado\servidor.fingerprint');
```

## Sem servidor: só gerar os arquivos

```pascal
vGen := TRALSelfSignedPlugin.Create(nil);
vGen.Folder := 'C:\certs';
vGen.FileName := 'api';
vGen.HostNames.Text := 'api.local'#13'192.168.1.10'#13'localhost';
vGen.Generate;          // api.crt, api.key e api.pfx
vGen.Free;
```

## Casos especiais

- **mORMot2 no Windows:** precisa de Windows 10 1709 / Server 2019 ou mais novo.
- **mORMot2 `smHttpSys`:** grava no repositório do Windows; o programa precisa
  rodar **como administrador** (como o `netsh`). A reserva da URL (`netsh http add
  urlacl`) continua sendo sua.
- Ligado a um servidor que já está rodando em `http`, reinicia em `https`.
- **Broker MQTT** `2.0 🚧`: ligado ao `TRALMQTTBroker`, o certificado serve a
  `TLSPort` (8883) e é trocado com as conexões abertas; ver [Segurança no MQTT](mqtt-seguranca).

## Eventos

| Evento | Quando |
|---|---|
| `OnCertificateCreated(Impressão)` | criou um certificado novo |
| `OnCertificateRenewed(Antiga, Nova)` | renovou |
| `OnError(Exceção)` | falhou; `State = sssFailed` e `LastError` guarda a mensagem |

## Veja também
- [HTTPS no cliente](https-cliente-ral)
- [Plugins](plugins)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `SelfSignedExample`: HTTPS com certificado gerado sozinho, cliente por pin ([`Delphi/Console/SelfSignedExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/SelfSignedExample) e [`Lazarus/Console/SelfSignedExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/SelfSignedExample)).
- `HttpSysCertExample`: certificado ligado ao http.sys pelo programa ([`Delphi/Console/HttpSysCertExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/HttpSysCertExample)).
