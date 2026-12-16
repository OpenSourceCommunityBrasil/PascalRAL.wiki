[Home](home) \> [Redis e Valkey](redis) \> Alta disponibilidade com Sentinel 🚧
# Alta disponibilidade com Sentinel

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Vale para a 2.0 · Delphi XE em diante e Lazarus/FPC 3.2 em diante · Nível: avançado

**Em uma frase:** o `TRALRedisSentinel` pergunta aos Sentinels do Redis (ou do Valkey) onde
está o master, e o `TRALRedisClient` que aponta para ele conecta lá, continua trabalhando
quando o master cai e, se você quiser, lê das réplicas.

**Você vai precisar:** o pacote `RALStoreRedisPackage` e um grupo Sentinel já montado (um
master, ao menos duas réplicas e três Sentinels: com dois a eleição não tem maioria quando
um cai). O RAL não sobe nem configura o Sentinel.

## Na IDE, sem código

1. Solte um `TRALRedisSentinel` (paleta **RAL - Standalone**). Em `Sentinels` escreva um
   `host:porta` por linha (a porta padrão é 26379) e em `MasterName` o nome do grupo (o
   `sentinel monitor <nome> ...` do `sentinel.conf`).
2. Se os Sentinels têm senha, `Password` (e `UserName`). **É outra senha**: a dos nós de
   dados fica no `TRALRedisClient`.
3. No `TRALRedisClient`, aponte `Sentinel` para o componente. `Host` e `Port` do cliente
   deixam de valer; `Password` continua sendo a dos nós de dados.
4. Para receber os eventos, ligue `Active` do `TRALRedisSentinel` (uma conexão e uma thread
   só dele) e use `OnMasterSwitch`, `OnInstanceDown`, `OnInstanceUp`, `OnEvent`.

## Em código

```pascal
Sentinel := TRALRedisSentinel.Create(nil);
Sentinel.Sentinels.Add('10.0.0.11:26379');
Sentinel.Sentinels.Add('10.0.0.12:26379');
Sentinel.Sentinels.Add('10.0.0.13:26379');
Sentinel.MasterName := 'meugrupo';
Sentinel.Password := 'senha-dos-sentinels';

Redis := TRALRedisClient.Create(nil);
Redis.Sentinel := Sentinel;
Redis.Password := 'senha-dos-dados';
Redis.SetValue('chave', 'valor');
```

## O que o cliente faz quando o master cai

- **Descobre o master** com `SENTINEL get-master-addr-by-name`, sem falar com os Sentinels
  por conta própria: toda a lógica de Sentinel fica no componente. Depois de conectar, o
  cliente confere com `ROLE` que o nó é mesmo o master (um nó que acabou de ser rebaixado
  ainda atende na conexão velha).
- **Repete sozinho** quando a conexão não abre e quando o servidor responde `-READONLY`,
  `-LOADING` ou `-MASTERDOWN` (nada foi executado). Quando a conexão cai **depois** de o
  comando sair, só repete se ele é de leitura; um `INCR` não é repetido, para não somar
  duas vezes. `RetryUnsafe := True` repete tudo (e aceita o risco). Um pipeline só repete
  se todos os comandos dele são de leitura.
- **Tempo máximo**: `SentinelFailoverTimeout` (15000 ms) é o tempo total que um comando
  espera um novo master, com `SentinelRetryDelay` (200 ms) entre as tentativas. Estourou, o
  erro sobe.
- Depois de uma troca, as conexões velhas são descartadas (`Generation`); o
  `TRALRedisSubscriber` reconecta no mesmo instante, sem esperar o `ReconnectInterval`.

> [!WARNING]
> A replicação do Redis é **assíncrona**: uma escrita que o master confirmou e ainda não
> chegou à réplica promovida **se perde** na troca. O RAL não esconde isso. Para exigir a
> réplica antes de confirmar, ponha `['WAIT','1','100']` como último comando de um
> `TRALRedisPipeline`.

## Ler das réplicas

`ReadMode` do cliente: `rrmMaster` (padrão), `rrmReplicaPreferred` (réplica, e se nenhuma
atende, o master) ou `rrmReplica` (só réplica; sem nenhuma, levanta o erro). Só os comandos
de leitura vão para elas (`GetValue`, `HashGet`, `HashGetAll`, `ListRange`, `SetMembers`,
`Exists`, `TimeToLive`, `CommandRead`); `Command`, `Eval`, pipelines e transações vão sempre
para o master, e o `Scan` também (o cursor é de um nó só). As réplicas saem de
`SENTINEL replicas`, sem as que estão fora do ar, desconectadas do master há mais de 30 s
ou com prioridade 0, e se revezam. Uma réplica que falha fica de lado até a lista ser
relida (`ReplicaRefreshInterval`, 30000 ms).

Uma leitura numa réplica pode devolver o valor de um instante atrás. O
`TRALRedisStore` lê do master (`AllowReplicaReads := False`); ligue só se aceita isso.

## Eventos e números

`OnMasterSwitch` (endereço velho e novo), `OnInstanceDown`/`OnInstanceUp` (`+sdown`,
`-sdown`, `+odown`, `-odown`) e `OnEvent` (o canal cru) vêm da conexão de eventos, que roda
o `PSUBSCRIBE *` num Sentinel e troca de Sentinel se ele cai. Eventos de outros grupos são
ignorados. `SynchronizeEvents` entrega na thread principal.

`Stats` (nos dois componentes) conta trocas, `+sdown`, `+odown`, tentativas do cliente e
leituras em réplicas. `AddMetrics(Saida)` escreve esses números em texto Prometheus
(`ral_redis_sentinel_master_switches_total`, `ral_redis_client_failover_retries_total`...)
para o `OnCollect` do `TRALMetricsPlugin`.

`Failover` pede um `SENTINEL FAILOVER` (troca limpa, sem o master cair).

## Erros comuns

| sintoma | causa | o que fazer |
|---|---|---|
| "Nenhum Sentinel conhece o grupo" | `MasterName` diferente do `sentinel monitor` | copie o nome exato |
| "Nenhum Sentinel responde" (com a lista) | endereços errados, porta fechada, ou anunciados com um IP que o cliente não alcança | confira `Sentinels` e o `sentinel announce-ip` |
| `ERALRedisErrorAuth` ao falar com o Sentinel | senha dos dados no lugar da dos Sentinels (ou o contrário) | `Password` do `TRALRedisSentinel` é a dos Sentinels |
| o master que o Sentinel dá é uma réplica | o Sentinel ainda não atualizou; o cliente confere o `ROLE` e tenta de novo | espere, ou aumente `SentinelFailoverTimeout` |
| o endereço devolvido é de uma rede interna | Sentinel em Docker/NAT anuncia o IP de dentro | `announce-ip` nos nós e nos Sentinels |

## Limites

- TLS nos Sentinels usa o `SSL` do componente (a regra do certificado é a do `TRALClient`);
  o cliente fala TLS com os nós pelo `SSL` dele. Nomes de host no lugar de IP dependem de
  `resolve-hostnames` no Sentinel.
- Redis Cluster não faz parte: é outro protocolo.

## Veja também

- [Redis e Valkey](redis)
- [Hubs](hubs) 🚧 (o backplane segue o master)
- [Log, erros, limites, saúde](operacao) 🚧 (`TRALMetricsPlugin`)

## Exemplos

No repositório [PascalRAL-Samples](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples), branch `dev`, um recurso por exemplo (as variáveis `RAL_SENTINEL` e `RAL_SENTINEL_MASTER` dizem onde está o grupo):

- `RedisSentinelExample`: achar o master e escrever pelo Sentinel ([`Delphi/Console/RedisSentinelExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/RedisSentinelExample) e [`Lazarus/Console/RedisSentinelExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/RedisSentinelExample)).
- `RedisSentinelEventsExample`: os eventos do Sentinel ([`Delphi/Console/RedisSentinelEventsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/RedisSentinelEventsExample) e [`Lazarus/Console/RedisSentinelEventsExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/RedisSentinelEventsExample)).
- `RedisReplicaReadExample`: ler das réplicas ([`Delphi/Console/RedisReplicaReadExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Delphi/Console/RedisReplicaReadExample) e [`Lazarus/Console/RedisReplicaReadExample`](https://github.com/OpenSourceCommunityBrasil/PascalRAL-Samples/tree/dev/Lazarus/Console/RedisReplicaReadExample)).
