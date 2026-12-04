# Instalação pelo DPM 🚧

[Home](home) \> [Instalação](Instalacao) \> DPM

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Os pacotes do RAL ainda **não foram publicados** no
> [delphi.dev](https://delphi.dev): os comandos desta página passam a funcionar quando forem.
> Até lá, dá para testar com um feed local montado a partir dos fontes (seção
> [Feed local](#feed-local)).

**Em uma frase:** o [Delphi Package Manager](https://github.com/DelphiPackageManager/DPM)
(DPM) baixa o RAL, compila no seu Delphi e liga ao **seu projeto**, sem mexer no
*library path* da IDE.

**Você vai precisar:**
- Delphi **XE2, XE5 ou do 10 Seattle ao 13** (os que o RAL provou pelo DPM; tabela abaixo).
  Lazarus não é atendido pelo DPM: use o [instalador](instalador) ou a
  [instalação no Lazarus](instalacao_lazarus).
- O DPM instalado (o instalador dele põe o `dpm.exe` e o plugin da IDE): veja
  [docs.delphi.dev](https://docs.delphi.dev).
- O Delphi aberto ao menos uma vez nesta conta de usuário: o DPM acha o Delphi pelo
  registro (`HKCU\Software\Embarcadero\BDS\<versão>\RootDir`).

## Como o DPM trabalha

- As referências ficam **no `.dproj` do projeto**, não na IDE. Cada projeto escolhe os
  seus pacotes e a versão exata deles.
- O DPM compila o RAL no seu computador, com o seu Delphi, e guarda o resultado no cache
  (`%APPDATA%\.dpm\package_cache\<delphi>\<id>\<versão>`, por exemplo
  `delphi13.0\OpenSourceCommunityBrasil.PascalRAL\2.0.0`): `lib\<plataforma>` com as
  `.dcu`/`.dcp` e `bpl\<plataforma>` com as `.bpl`.
- No projeto entram o caminho de busca (`DPMSearch`, um por plataforma) e a lista de
  pacotes (`<DPM><Packages>`). Quem abre o projeto em outra máquina roda `dpm restore`.
- Os pacotes de design (componentes na paleta) a IDE carrega **por projeto**, pelo plugin do
  DPM. As `.bpl` levam o sufixo da versão do Delphi: `PascalRALDsgn370.bpl` no 13.

## Instalar

1. Escolha o motor e os recursos (tabela de ids abaixo). Cada id traz sozinho o que ele
   pede: instalar `.Module.MCP` traz o núcleo e o `.Module.JSONRPC`.
2. Na pasta do projeto:

   ```bat
   dpm install OpenSourceCommunityBrasil.PascalRAL.Engine.Indy MeuServidor.dproj
   ```

   Mais de um recurso: um `dpm install` por id
   (`dpm install OpenSourceCommunityBrasil.PascalRAL.Plugin.Auth MeuServidor.dproj`...).
3. Abra o projeto no Delphi e compile. As units do RAL (`RALServer`, `RALIndyServer`...)
   já estão no caminho de busca.
4. Em outra máquina, ou depois de limpar o cache: `dpm restore MeuServidor.dproj`.

Para o servidor de sempre num comando só, o id `OpenSourceCommunityBrasil.PascalRAL.Server`
não tem fonte: só traz o núcleo, o motor Indy e os plugins de autenticação.

Opções úteis do `dpm install`:

| opção | quando |
|---|---|
| `-compiler=13.0` | o DPM deduz o Delphi do `ProjectVersion` do `.dproj`, e alguns valores são ambíguos (o 20.3 vale para o 12); diga qual |
| `-platforms=Win32,Win64` | só essas plataformas (o padrão são as do projeto) |
| `-version=2.0.0` | uma versão que não é a mais nova |

Um exemplo pronto, com o `.dproj` já com as referências:
[DpmExample](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/DpmExample).

## Os ids

Todo id começa com `OpenSourceCommunityBrasil.PascalRAL`; a tabela mostra o resto. **Depende
de** é o que vem junto sozinho (núcleo = `OpenSourceCommunityBrasil.PascalRAL`). Todas as
versões andam juntas: o `.Engine.Indy` 2.0.0 pede o núcleo 2.0.0. Win32 e Win64 em todos;
Linux64 na última coluna; todo id que tem Linux64, menos o `.Database.FireDAC`, também tem
Android e Android64 do Delphi 10.4 ao 13. Os pacotes de design (os `...Dsgn`) vêm no mesmo id do pacote de
runtime e só valem na IDE (Win32, e Win64 do 12 em diante).

| id | pacotes do Delphi | depende de | Delphi | Linux64 |
|---|---|---|---|---|
| *(só o prefixo)* | `PascalRAL` + `PascalRALDsgn`, `RALWizardDsgn` | — | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Client.LiveBindings` | `RALClientLiveBindingsPackage` | `núcleo` | XE5, 10 a 13 | 10.3 em diante |
| `.Compress.Brotli` | `RALCompressBrotliPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Compress.ZStd` | `RALCompressZStdPackage` | `núcleo` | XE2, XE5, 10 a 13 | não |
| `.Crypto.Curves` | `RALCryptoCurvesPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Crypto.Password` | `RALCryptoPasswordPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Database.FireDAC.DAO` | `RALDBFireDACDAOPackage` | `.Database` | 10 a 13 | não |
| `.Database.FireDAC` | `RALDBFireDACPackage` + `RALDBFireDACDsgn` | `.Database` | 10 a 13 | 10.3 em diante |
| `.Database` | `RALDBPackage` + `RALDBDsgn` | `.Storage` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.FastCGI` | `FastCGIRAL` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.InProc` | `InProcRAL` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.Indy` | `IndyRAL` | `núcleo`, Indy do Delphi | 10 a 13 | 10.3 em diante |
| `.Engine.MsQuic` | `MsQuicRAL` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.NetHttp` | `NetHttpRAL` | `núcleo` | 10 a 13 | 10.4 em diante |
| `.Engine.NgHttp2` | `NgHttp2RAL` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.SCGI` | `SCGIRAL` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.Sagui` | `SaguiRAL` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.Uwsgi` | `UwsgiRAL` | `núcleo`, `.Engine.SCGI`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Engine.WebBroker` | `WebBrokerRAL` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Hosting.Container` | `RALHostingContainerPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Hosting.JobQueue` | `RALHostingJobQueuePackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Hosting.JobQueueDB` | `RALHostingJobQueueDBPackage` | `.Database`, `.Hosting.JobQueue` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Hosting.Task` | `RALHostingTaskPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Hosting` | `RALHostingPackage` | `núcleo`, `.Plugin.Observability` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Chat` | `RALModuleChatPackage` + `RALModuleChatDsgn` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatDB` | `RALModuleChatDBPackage` | `núcleo`, `.Database` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatDiscord` | `RALModuleChatDiscordPackage` + `RALModuleChatDiscordDsgn` | `núcleo`, `.Crypto.Curves`, `.Module.Chat`, `.Module.WebSocket`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatMeta` | `RALModuleChatMetaPackage` + `RALModuleChatMetaDsgn` | `núcleo`, `.Module.Chat` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatSlack` | `RALModuleChatSlackPackage` + `RALModuleChatSlackDsgn` | `núcleo`, `.Module.Chat`, `.Module.WebSocket`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatTeams` | `RALModuleChatTeamsPackage` + `RALModuleChatTeamsDsgn` | `núcleo`, `.Module.Chat` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatTelegram` | `RALModuleChatTelegramPackage` + `RALModuleChatTelegramDsgn` | `núcleo`, `.Module.Chat` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.ChatWhatsAppWeb` | `RALModuleChatWhatsAppWebPackage` + `RALModuleChatWhatsAppWebDsgn` | `núcleo`, `.Crypto.Curves`, `.Module.Chat`, `.Module.Protobuf`, `.Module.WebSocket`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Controllers` | `RALModuleControllersPackage` | `núcleo`, `.Module.Objects` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.EventBus` | `RALModuleEventBusPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.EventBusMQTT` | `RALModuleEventBusMQTTPackage` | `núcleo`, `.Module.EventBus`, `.Module.MQTT` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.GraphQL` | `RALModuleGraphQLPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.GraphQLDB` | `RALModuleGraphQLDBPackage` | `núcleo`, `.Database`, `.Module.GraphQL` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Grpc` | `RALModuleGrpcPackage` | `núcleo`, `.Module.Protobuf` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Hypermedia` | `RALModuleHypermediaPackage` | `núcleo`, `.Module.Web` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.JSONRPC` | `RALModuleJSONRPCPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.MCP` | `RALModuleMCPPackage` | `núcleo`, `.Module.JSONRPC` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.MCPDB` | `RALModuleMCPDBPackage` | `.Database`, `.Module.MCP` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.MQTT` | `RALModuleMQTTPackage` + `RALModuleMQTTDsgn` | `núcleo`, `.Net`, `.Plugin.Auth` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.MQTTDB` | `RALModuleMQTTDBPackage` + `RALModuleMQTTDBDsgn` | `.Database`, `.Module.MQTT` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Mail` | `RALModuleMailPackage` + `RALModuleMailDsgn` | `núcleo`, `.Crypto.Curves`, `.Hosting.JobQueue`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Objects` | `RALModuleObjectsPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Protobuf` | `RALModuleProtobufPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Proxy` | `RALModuleProxyPackage` + `RALModuleProxyDsgn` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.SOAP` | `RALModuleSOAPPackage` + `RALModuleSOAPDsgn` | `.Module.XML` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.SignalR` | `RALModuleSignalRPackage` | `núcleo`, `.Module.WebSocket`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Stateful` | `RALModuleStatefulPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Swagger` | `RALModuleSwaggerPackage` | `.Plugin.Auth` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.Web` | `RALModuleWebPackage` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.WebSocket` | `RALModuleWebSocketPackage` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.WebSocketMQTT` | `RALModuleWebSocketMQTTPackage` | `.Module.MQTT`, `.Module.WebSocket` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.WebSocketRedis` | `RALModuleWebSocketRedisPackage` | `núcleo`, `.Module.WebSocket`, `.Net`, `.Store.Redis` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Module.XML` | `RALModuleXMLPackage` | `.Storage` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Net` | `RALNetPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.Auth` | `RALPluginAuthPackage` | `núcleo`, `.Crypto.Password` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.Cache` | `RALPluginCachePackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.FeatureFlags` | `RALPluginFeatureFlagsPackage` | `núcleo`, `.Hosting` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.Forwarded` | `RALPluginForwardedPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.Observability` | `RALPluginObservabilityPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.TLS` | `RALPluginTLSPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Plugin.Traffic` | `RALPluginTrafficPackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Server` | (nenhum: só junta outros ids) | `núcleo`, `.Engine.Indy`, `.Plugin.Auth` | 10 a 13 | 10.3 em diante |
| `.Storage.BSON` | `RALStorageBSONPackage` | `.Storage` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Storage` | `RALStoragePackage` | `núcleo` | XE2, XE5, 10 a 13 | 10.3 em diante |
| `.Store.Redis` | `RALStoreRedisPackage` | `núcleo`, `.Net` | XE2, XE5, 10 a 13 | 10.3 em diante |

## Qual Delphi tem o Indy bom

O `IndyRAL` pede o Indy **10.6.2** ou mais novo. O DPM compila sem o *library path* da IDE:
ele só enxerga o Indy que **veio com o Delphi**, nunca um Indy atualizado à mão. Por isso o
`.Engine.Indy` (e o `.Server`, que o traz) só existe no DPM onde o Indy de fábrica chega lá:

| Delphi | Indy que vem com ele | `.Engine.Indy` pelo DPM |
|---|---|---|
| XE2 | 10.5.8 | não |
| XE5 | 10.6.0 | não |
| 10 Seattle | 10.6.2.5311 | sim |
| 10.1 Berlin | 10.6.2.5341 | sim |
| 10.2 Tokyo, 10.3 Rio | 10.6.2.5366 | sim |
| 10.4 Sydney, 11 Alexandria, 12 Athens | 10.6.2 | sim |
| 13 Florence | 10.6.3 | sim |

No XE2 e no XE5 o resto do RAL funciona pelo DPM com outro motor (`.Engine.Sagui`,
`.Engine.MsQuic`, `.Engine.WebBroker`, `.Engine.InProc`...). Quem quer o motor Indy
nesses Delphi [atualiza o Indy](atualizar_indy) e instala o RAL inteiro pelo
[instalador](instalador) ou à mão ([Instalação no Delphi](instalacao_delphi)), nunca
misturando com o DPM na mesma IDE (veja [Convivência com o instalador](#convivência-com-o-instalador)).

## O que não está no DPM, e por quê

| pacote | por quê | use |
|---|---|---|
| `SynopseRAL` (motor mORMot2) | o mORMot2 não tem pacote no DPM, e o DPM só acha o que vem com o Delphi ou de outro pacote DPM | instalador ou manual |
| `RALDBZeosPackage`, `RALDBZeosDsgn` | o Zeos também não tem pacote no DPM | instalador ou manual |
| `XSocketRAL` | a Delphi-Cross-Socket também não | instalador ou manual |
| `UniGUIRAL`, `UniGUIRALDsgn` | o uniGUI é comercial e não se distribui por pacote aberto | instalador ou manual, com o uniGUI instalado |
| `KwikRAL`, `OkHttpRAL` | são só Android; compilam no Delphi 10.4 a 13, mas ainda não têm especificação no DPM | instalador ou manual |
| Delphi XE, XE3, XE4, XE6, XE7, XE8 | o RAL não foi provado nessas versões pelo DPM (o XE nem é atendido pelo DPM) | instalador ou manual |
| Android antes do Delphi 10.4 | o compilador móvel do 10.0 ao 10.3 (NEXTGEN) não tem `AnsiString`/`UTF8String` | instalador ou manual |
| iOS e macOS | os pacotes compilam (macOS 32 do XE2 ao 10.3; iOS e macOS 64/ARM64 do 10.4 ao 13), mas a ligação não foi provada sem um Mac | instalador ou manual |
| Android do `RALDBFireDACPackage`, `RALCompressBrotliPackage`, `RALCompressZStdPackage`, `RALDBFireDACDAOPackage` | o FireDAC móvel não tem os drivers de MySQL e PostgreSQL; os outros três só existem no Windows | instalador ou manual |
| Lazarus | o DPM é só do Delphi | [instalação no Lazarus](instalacao_lazarus) |

Quando o mORMot2 e o Zeos tiverem pacote no DPM, o `.Engine.Synopse` e o `.Database.Zeos`
entram na lista.

## Convivência com o instalador

O [instalador](instalador) (e a instalação manual) registra os pacotes **na IDE**, para
todos os projetos. O DPM carrega os pacotes de design **por projeto**. Com os dois na mesma
IDE, ela recusa a mesma `.bpl` carregada duas vezes
(`... contains unit ..., which is also contained in package ...`).

- **Escolha um caminho por IDE.** Um Delphi 12 com o RAL pelo instalador e um Delphi 13
  só com o DPM convivem bem na mesma máquina.
- Vai passar a usar o DPM numa IDE que já tem o RAL: tire os pacotes do RAL dela antes
  (`Component > Install Packages`, desmarque e remova os do RAL, ou desinstale pelo
  instalador).
- O caminho de busca que o instalador põe no *library path* também atrapalha: o projeto
  compilaria as units do RAL de lá. Tire-o junto.

## Feed local

Para testar antes da publicação (ou testar uma mudança no RAL), monte um feed numa pasta
a partir dos fontes. Os comandos estão em `pkg/DPM/README.md`, no repositório:

```bat
dpm pack pkg\DPM\OpenSourceCommunityBrasil.PascalRAL.dspec -version=2.0.0 -b=. -o=C:\feeds\pascalral
dpm sources add -name=ral-local -source=C:\feeds\pascalral
dpm install OpenSourceCommunityBrasil.PascalRAL.Engine.Indy MeuServidor.dproj -Sources=ral-local
```

Um `dpm pack` por id que o projeto vai usar (e pelos que eles pedem). O `-Sources=ral-local`
impede o DPM de procurar os mesmos ids no delphi.dev.

## Erros comuns

| mensagem | causa | o que fazer |
|---|---|---|
| `Unable to find install location for compiler [delphi13.0]` | o DPM não achou o Delphi no registro desta conta | abra o Delphi uma vez nesta conta; confira `RootDir` em `HKCU\Software\Embarcadero\BDS\<versão>` |
| o DPM escolheu o Delphi errado | `ProjectVersion` ambíguo no `.dproj` | `-compiler=13.0` (ou a sua versão) |
| `Cannot load package ... also contained in package ...` | o RAL também está instalado na IDE | [Convivência com o instalador](#convivência-com-o-instalador) |
| `.Engine.Indy` não aparece para o XE2/XE5 | o Indy desses Delphi está abaixo do 10.6.2 | outro motor, ou o instalador ([Qual Delphi tem o Indy bom](#qual-delphi-tem-o-indy-bom)) |
| `F1026 File not found: 'mormot...'`, `'ZConnection'` | um recurso que não está no DPM | [O que não está no DPM](#o-que-não-está-no-dpm-e-por-quê) |

## Veja também
- [Instalação](Instalacao)
- [Instalador](instalador)
- [Instalação no Delphi](instalacao_delphi)
- [Atualizar o Indy](atualizar_indy)
- [Pacotes do RAL por dentro](internos-pacotes) (para quem mantém os pacotes)
