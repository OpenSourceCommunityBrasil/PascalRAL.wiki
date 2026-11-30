# Qual motor escolher?
[Home](home) \> Qual motor escolher?

**Em uma frase:** o motor é quem conversa com a rede; o seu código é o mesmo em
todos. Escolha pelo cenário abaixo e troque depois, se precisar, mudando duas linhas.

> [!NOTE]
> As medições de desempenho estão sendo refeitas com um roteiro padronizado e
> entram aqui quando estiverem prontas.

## Por cenário

| Cenário | Servidor | Cliente | Configuração recomendada |
|---|---|---|---|
| **API na rede da empresa**, Windows, dezenas de usuários | Indy ou mORMot2 | netHTTP (sem DLL) ou Indy | o padrão de cada um |
| **Delphi antigo** (7 a 2007) | mORMot2 | mORMot2 | — |
| **API na internet atrás do nginx** (HTTPS no nginx) | mORMot2 | — | `Mode := smAsync` (`1.2`); servidor em `http` só para o nginx ([nginx](https-externo)) |
| **Muitas conexões abertas e paradas** (apps que ficam conectados) | mORMot2 | — | `Mode := smAsync` (`1.2`: conexão parada custa só o socket, não uma thread) e `MaxConnections` |
| **Windows Server com HTTP/2** e certificado do Windows | mORMot2 | netHTTP com `HTTPVersion := rhv2` | `Mode := smHttpSys` (`1.2`, [HTTP/2](http2)) |
| **Rotas demoradas** (consultas longas, chamadas a outros serviços) | mORMot2 `smThreads`, Indy, ou Sagui com `ThreadPerConnection` (`2.0 🚧`) | — | DBWare com [pool de conexões](dbware) |
| **Servidor assíncrono no Delphi 11+**, sem depender do mORMot2 | XSocket `2.0 🚧` ([Motor XSocket](motor-xsocket)) | XSocket ou Indy | `PoolCount`; HTTPS com PEM sem senha de chave |
| **Lazarus no Linux** | mORMot2 ou fpHTTP (fpHTTP não precisa de nada além do FPC) | fpHTTP ou mORMot2 | `cthreads` primeiro no `uses` |
| **Hospedagem que só aceita CGI** | CGI | — | assistente, opção CGI |
| **Atrás do nginx/Apache sem abrir porta HTTP**, processo que fica vivo | FastCGI `2.0 🚧` (ou SCGI, uwsgi) | — | [FastCGI](fastcgi), [SCGI e uwsgi](scgi-uwsgi) |
| **Dentro do IIS ou do Apache** (DLL/módulo) | WebBroker `2.0 🚧` | — | [IIS e Apache](iis-apache) |
| **Testes de integração** sem porta | InProc `2.0 🚧` | InProc | [Testes em memória](testes-em-memoria) |
| **Sistema UniGUI** | UniGUI | — | o servidor é o do UniGUI |
| **App Android** consumindo API | — | netHTTP (simples) ou OkHttp `1.2` (HTTP/2, pin) | `ebMultiThread` sempre ([Android](android)) |
| **Rede ruim / celular trocando de Wi-Fi para 4G**, RAL nos dois lados | MsQuic `1.2` | MsQuic ou Kwik `1.2` | [QUIC](quic) |
| **Servidor dentro do celular** | MsQuic `1.2` (Android 9+) | — | [Android](android) |
| **HTTPS sem preparar certificado** | qualquer um com HTTPS próprio | — | [Certificado automático](certificado-automatico) `2.0 🚧` |
| **Resposta aos pedaços** (progresso, SSE, MCP) | Indy, fpHTTP, Sagui ou mORMot2 `smThreads` | Indy, fpHTTP ou mORMot2 | [Resposta em fluxo](resposta-em-fluxo) `2.0 🚧` |

## Motores lado a lado

| Motor | Servidor | Cliente | Delphi | Lazarus | HTTPS próprio | HTTP/2 | Precisa instalar | Fluxo `2.0 🚧` |
|---|---|---|---|---|---|---|---|---|
| Indy | sim | sim | sim | sim | sim (OpenSSL 1.0.2) | não | Indy 10.6.2+; DLLs do OpenSSL para HTTPS | ao vivo |
| mORMot2 | sim | sim | 2009+ | sim | sim (Windows: SChannel; Linux: OpenSSL) | servidor `smHttpSys` | mORMot2 | `smThreads` |
| Sagui | sim | não | 2009+ | sim | sim (libsagui com TLS) | não | `libsagui` (.dll/.so) | ao vivo |
| fpHTTP | sim | sim | não | sim | sim (OpenSSL) | não | nada (vem com o FPC); DLLs do OpenSSL para HTTPS | ao vivo |
| NetHTTP | não | sim | XE8+ | não | sim (do sistema) | cliente, no Windows | nada | no fim |
| CGI | sim | não | sim | sim | do servidor da frente | não | IIS, Apache ou nginx | Lazarus |
| UniGUI | sim | não | sim | não | do UniGUI | não | UniGUI | no fim |
| FastCGI `2.0 🚧` | sim | não | sim | sim | do servidor da frente | do servidor da frente | nginx, Apache ou IIS | ao vivo |
| SCGI, uwsgi `2.0 🚧` | sim | não | sim | sim | do servidor da frente | do servidor da frente | nginx ou Apache | ao vivo |
| WebBroker `2.0 🚧` | sim (ISAPI, Apache) | não | sim | Apache | do IIS/Apache | do IIS/Apache | IIS ou Apache 2.4 | no fim |
| InProc `2.0 🚧` | sim | sim | sim | sim | — | — | nada (só testes) | no fim |
| NgHttp2 `2.0 🚧` | sim (só HTTP/2) | sim (só HTTP/2) | sim | sim | sim (OpenSSL 3) | sim ([Motor NgHttp2](motor-nghttp2)) | `nghttp2` (.dll/.so) | ao vivo |
| XSocket `2.0 🚧` | sim | sim | 11+ | não | sim (OpenSSL 3; o cliente não confere o certificado) | não | Delphi-Cross-Socket (fontes) | ao vivo no servidor |
| AdvancedHTTP `2.0 🚧` (experimental) | sim | não | não | só FPC 3.3.1+ | sim (OpenSSL; defeitos no Windows) | não | AdvancedHTTPServer (fontes) | ao vivo, menos em TLS no Windows |
| MsQuic `1.2` | sim | sim | sim | sim | obrigatório | — (QUIC) | `msquic` (.dll/.so) | no fim |
| OkHttp `1.2` | não | Android | sim | não | sim | sim | 2 jars | no fim |
| Kwik `1.2` | não | Android 8+ | sim | não | obrigatório | — (QUIC) | 5 jars | no fim |

## Sobre threads (por que o cenário importa)

| Motor / modo | Como atende |
|---|---|
| Indy, mORMot2 `smThreads` | uma thread por conexão aberta: simples; muitas conexões paradas = muitas threads |
| mORMot2 `smAsync`, `smHttpSys` (`1.2`) | poucas threads atendem muitas conexões |
| Sagui | grupo de threads (`PoolCount`), ou uma por conexão com `ThreadPerConnection` (`2.0 🚧`, padrão) | ao vivo |
| fpHTTP | um pedido por conexão; grupo de threads reaproveitadas na `2.0 🚧` | ao vivo |

Para segurar picos sem cair, na `2.0 🚧`: [`TRALConcurrencyPlugin`](desempenho).

## Veja também
- [Compatibilidade](compatibilidade)
- [Desempenho](desempenho)
- [Resposta em fluxo](resposta-em-fluxo)
- [Planilha de testes de stress (antiga)](guias-externos)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo:

- `ClientEnginesExample`: o mesmo pedido por cada motor de cliente ([`Delphi/Console/ClientEnginesExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/ClientEnginesExample) e [`Lazarus/Console/ClientEnginesExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/ClientEnginesExample)).
