[Home](home) \> [HTTPS](https) \> Plugin de TLS
# Plugin de TLS (TRALSSLPlugin)

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

**Em uma frase:** um perfil de TLS único para o servidor (certificado, versão mínima e
grupos de troca de chaves) que vale para o motor, sem configurar o `SSL` de cada um.

**Você vai precisar:** RAL 2.0, o pacote `RALPluginSSLPackage` (requer `RALNetPackage`)
e as DLLs/bibliotecas do OpenSSL 3 na máquina.

## Em 4 linhas

```pascal
uses RALSSLPlugin;

PluginTLS1.Server := Servidor;
PluginTLS1.CertFile := 'cert.pem';
PluginTLS1.KeyFile := 'chave.pem';
Servidor.Active := True;   // já sobe em https
```

## Regras

- **O HTTPS do servidor é do plugin, só dele**: o `SSL.Enabled` e as propriedades de
  `SSL` do motor são ignorados. Com o plugin ligado há HTTPS; sem plugin, ou com
  `Enabled := False`, o servidor atende só http, mesmo que o motor tenha um certificado
  configurado.
- **SNI e TLS mútuo:** `SNICertificates` (linhas `nome=cert.pem,chave.pem`; `*.exemplo.com` cobre um nível) dá outros certificados a outros nomes, e `ClientCAFile` (com `RequireClientCert`) pede certificado ao cliente. Valem nos motores servidos pelo TLS do RAL (NgHttp2, terminador do Sagui/AdvancedHTTP, MQTT, e-mail, balanceador); Indy, fpHTTP e mORMot2 só usam arquivos e não pedem. Provado com `openssl s_client`.
- Atrás do terminador o motor escuta só no loopback: a porta em texto puro não fica na rede, mas qualquer usuário local alcança; não deixe segredos ali. O terminador limita as conexões (`MaxConnections`, 10000) e o handshake (10 s).
- Sem OpenSSL na máquina, o servidor não sobe e a mensagem diz o motivo.
- O certificado vem de arquivos (`CertFile`/`KeyFile`/`KeyPassword`) ou de texto PEM
  (`CertPEM`/`KeyPEM`, que vence os arquivos).

## Quais motores atendem

| motor | como usa o plugin |
|---|---|
| NgHttp2 | contexto TLS do próprio RAL (h2 por ALPN; PEM e arquivos) |
| Indy, fpHTTP, mORMot2 (threads e async) | só arquivos; TLS 1.2 como mínimo no Indy |
| Sagui, AdvancedHTTP | pelo terminador (abaixo): o motor escuta só no loopback e o plugin serve o HTTPS na porta pública, com o libsagui sem TLS também |
| XSocket | PEM (os arquivos são lidos) |
| broker MQTT, servidores SMTP/POP3/IMAP, balanceador | o mesmo perfil, nas portas TLS |
| MsQuic | o certificado vem do plugin (QUIC não tem modo sem TLS: sem plugin ligado o servidor não sobe) |
| http.sys, CGI, UniGUI | não: o http.sys usa o repositório do Windows; CGI e UniGUI, o servidor da frente |

Veja também [HTTPS no motor](https-interno) e o [certificado automático](certificado-automatico).

## Motor sem TLS próprio: o terminador

`TRALTLSTerminator` (unit `RALTLSTerminator`) escuta na porta pública, termina o TLS com o
perfil do plugin e repassa os bytes, em claro, para uma porta local. Serve HTTP/1.1, WebSocket e
qualquer protocolo sobre TCP.

```pascal
Terminador := TRALTLSTerminator.Create(PluginTLS1);
Terminador.Start('', 443, 8080);   // porta pública, porta do motor
```

O motor atrás enxerga 127.0.0.1 como cliente e não recebe o certificado do cliente: não confie
no loopback no plugin de encaminhamento (`TRALForwardedPlugin`) quando houver um terminador.

No **Sagui** e no **AdvancedHTTP** o terminador é automático: com o plugin ligado ao servidor e
ligado (`Enabled`), o motor escuta numa porta livre do loopback e o plugin termina o TLS na `Port`
do servidor; com o plugin desligado o servidor atende só http, seja qual for o `SSL` do motor. O
`ClientInfo.IP` e a porta do cliente continuam sendo os do cliente de verdade (o plugin os repassa
ao motor), mas o certificado do cliente (TLS mútuo) não chega.

## Trocar o certificado com o servidor no ar

`TRALServer.SSLEnabled` diz se o servidor serve https **pelo plugin** (o `SSL.Enabled` do motor
não é mais lido). Um plugin que chega com o servidor já ligado (ou que passa a ter certificado
depois, como o `TRALSelfSignedPlugin` ao gerar o par) põe o TLS no ar na hora: o servidor deixa
de atender só http sem precisar de `Active := False/True`.

A renovação do certificado não derruba o listener. Indy, fpHTTP, MsQuic e mORMot2 trocam o
contexto TLS por baixo das conexões novas; o terminador do Sagui e do AdvancedHTTP (`TLSLayerReload`)
passa a usar o contexto novo e guarda o antigo até as conexões abertas acabarem. Uma conexão
que já estava aberta termina com o certificado com que começou.

No **mORMot2 sobre Windows** o motor lê PEM direto quando o TLS dele é a OpenSSL (a aplicação
carregou `mormot.lib.openssl11`, por exemplo com `OpenSslIsAvailable`). Sem isso ele usa o
SChannel, que só lê PKCS#12: o motor converte o par RSA do plugin (sem senha) num `.pfx`
temporário, apagado ao parar o servidor. Chave EC ou protegida por senha não passa por esse
caminho: use a OpenSSL ou entregue um `.pfx`.

## O plugin no cliente: TRALSSLClientPlugin

O cliente confia em quem o plugin disser. `TRALSSLClientPlugin` (mesma unit `RALSSLPlugin`,
paleta `RAL - Client Plugins`) liga-se a um cliente pela propriedade `Client`: um `TRALClient` ou
qualquer componente de cliente com a propriedade `SSL` (cliente MQTT e MQTT-SN, WebSocket,
Redis, SMTP, IMAP, POP3).

```pascal
PluginCliente1.Client := RALClient1;
PluginCliente1.CAFile := 'minha-ca.pem';       // CAs em que confiar (além das do sistema)
PluginCliente1.CertFile := 'cliente.crt';      // certificado do cliente (TLS mútuo)
PluginCliente1.KeyFile := 'cliente.key';
```

- `UseSystemCAs` (padrão ligado) soma as CAs do sistema; desligado, só vale `CAFile`/`CAPEM`.
- `MinVersion`, `KeyPassword` e o certificado em texto (`CertPEM`/`KeyPEM`, `CAPEM`) como no servidor.
- O certificado do servidor passa a ser verificado pela cadeia **e pelo nome do host**; um pin
  (`SSL.Pins`) ou o `OnValidateServerCert` ainda decidem primeiro.
- Com o plugin desligado (`Enabled := False`) o cliente segue as regras do `SSL` dele (pins, verificação).
- Motores do `TRALClient` que usam o plugin: Indy, fpHTTP e mORMot2 (só arquivos) e NgHttp2. Com
  o plugin ligado, netHTTP, OkHttp, Kwik, MsQuic e XSocket recusam a chamada https com
  `[RAL 1004]`.
