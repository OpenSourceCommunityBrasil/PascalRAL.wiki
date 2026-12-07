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

- **Com o plugin ligado ao servidor, ele manda**: o `SSL.Enabled` e as propriedades de
  `SSL` do motor são ignorados. `Enabled := False` no plugin desliga o HTTPS, mesmo que o
  motor tenha um certificado configurado. Sem o plugin, nada muda.
- Sem OpenSSL na máquina, o servidor não sobe e a mensagem diz o motivo.
- O certificado vem de arquivos (`CertFile`/`KeyFile`/`KeyPassword`) ou de texto PEM
  (`CertPEM`/`KeyPEM`, que vence os arquivos).

## Quais motores atendem

| motor | como usa o plugin |
|---|---|
| NgHttp2 | contexto TLS do próprio RAL (h2 por ALPN; PEM e arquivos) |
| Indy, fpHTTP, mORMot2 (threads e async) | só arquivos; TLS 1.2 como mínimo no Indy |
| Sagui, XSocket | PEM (os arquivos são lidos) |
| broker MQTT, servidores SMTP/POP3/IMAP, balanceador | o mesmo perfil, nas portas TLS |
| http.sys, MsQuic, CGI, UniGUI | ainda não: seguem o `SSL` do motor |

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
