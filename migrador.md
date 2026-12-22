[Home](home) \> [Atualizar de versão](atualizacao) \> Migrador de projetos
# Migrador de projetos 🚧

> [!IMPORTANT]
> **Em desenvolvimento (2.0).** Ainda não está numa versão lançada e pode mudar.

> Nível: iniciante

**Em uma frase:** o migrador leva um projeto Delphi ou Lazarus que usa o RAL 1.x para a versão
nova, mexendo no código, nos formulários e no projeto, e diz no fim o que ficou para você.

**Você vai precisar:** o projeto (a pasta ou o `.dproj`/`.lpi`) e, de preferência, uma cópia dele
ou o controle de versão em dia. O migrador faz a própria cópia de segurança se você pedir.

## O que ele faz

Além das versões do RAL, o migrador tem módulos de outros frameworks. Hoje existe o do REST DataWare
(1.4.3, 2.1 e a ponte RESTDW2RAL): veja [Migrar do REST DataWare](migrar-do-rdw).

O migrador conhece as versões 1.0, 1.1, 1.2 e 2.0 e aplica os passos entre elas em ordem
(1.0 → 1.1 → 1.2 → 2.0). Ele descobre sozinho de que versão o projeto é, pelas pistas que
encontra (propriedades nos formulários, units no `uses`, pacotes no projeto); quando não acha
pista, você escolhe a versão.

Em cada passo ele:

- troca as propriedades que viraram plugins na 2.0 (`CompressType`, `CORSOptions`,
  `CriptoOptions`, `Security`...) pelos [plugins](plugins) correspondentes, ligados ao servidor;
- renomeia units e pacotes que mudaram de nome e acrescenta as units e os pacotes novos que o
  código passou a precisar;
- reescreve chamadas que mudaram de sentido, quando consegue provar o que elas são (por exemplo,
  `Get(url, evento)` da 1.1 ganha `ebMultiThread`, que era o comportamento da 1.1);
- avisa, linha a linha, o que ele não pode decidir por você ("itens para fazer à mão") e o que
  mudou de comportamento sem mudar o código.

Formulários binários (`.dfm` antigos) só são migrados se você aceitar convertê-los para texto; o
conteúdo é o mesmo, só muda a forma de gravar.

## Pela janela

Abra o `ralmigrator` sozinho ou pelo link "Atualizar os meus projetos para a <versão>" no fim do
[instalador](instalador), que já chega com as versões escolhidas. As páginas:

1. **Idioma**: português, inglês ou espanhol.
2. **Projeto**: a pasta ou o arquivo do projeto; ele lista os projetos que encontrou.
3. **Versões**: a versão detectada (e as pistas que levaram a ela) e a versão de destino.
4. **Formulários binários**: converter para texto ou deixar de fora.
5. **Prévia**: os arquivos que vão mudar, com a diferença de cada um, o que vai precisar de você e o
   que mudou de comportamento. Nada foi gravado ainda.
6. **Aplicar**: grava. Marque "Fazer cópia de segurança antes de gravar" para poder desfazer depois.
7. **Relatório**: o que foi feito e o que falta, também gravado no projeto.
8. **Conferir** (opcional): compila o projeto migrado numa pasta temporária, com uma IDE que tenha
   o RAL de destino.

## Pela linha de comando

O `ralmigra` faz o mesmo sem janela:

```
ralmigra detectar <pasta>                  mostra a versão do RAL que o projeto usa e as pistas
ralmigra previa <pasta> [--para=2.0]       mostra o que mudaria, sem gravar nada
ralmigra aplicar <pasta> --backup          grava a migração e o relatório
ralmigra desfazer <pasta>                  volta ao que havia antes, pela cópia de segurança
ralmigra conferir <pasta> --ide=<raiz da IDE> --ral=<raiz do RAL>
```

Sem `--de=` a versão de origem é detectada; sem `--para=`, o destino é a mais nova. Códigos de
saída: 0 nada a fazer à mão, 1 sobrou item manual, 2 erro, 3 recusado (o destino é mais velho que
a origem).

## O que fica no projeto

- `MIGRACAO-RAL-<de>-<para>.md` e `.html`: o relatório, com os itens para fazer à mão (arquivo e
  linha) e as mudanças de comportamento, cada uma com o link da explicação nesta wiki.
- `_ral-migracao/`: a cópia de segurança (um `.zip` por migração), só quando você pediu. O desfazer
  restaura dela, inclusive um relatório de uma rodada anterior que a nova sobrescreveu.

Um projeto que já está na versão de destino não ganha relatório: o migrador diz que não havia
passo a aplicar.

## Erros comuns

| Sintoma | Causa | O que fazer |
|---|---|---|
| "Não foi possível detectar a versão de origem" | o projeto não tem nenhuma pista (um programa de console só com código, por exemplo) | informe `--de=` (ou escolha a versão na página Versões) |
| Sobrou item manual | uma mudança que depende da sua intenção (um cast, um evento sobrescrito) | siga o relatório: cada item tem arquivo, linha e o que fazer |
| "Class ... not found" ao abrir o formulário migrado | o pacote novo que guarda a classe não está instalado | instale os pacotes da 2.0 pelo [instalador](instalador) |

## Veja também

- [Migrar do REST DataWare](migrar-do-rdw): tirar o RDW do projeto e ficar só com o RAL 2.0.
- [Migrar para a 2.0](migrar-para-2.0): pastas, pacotes e units que mudaram.
- [Atualizar de versão](atualizacao): o que muda no comportamento a cada versão.
- [Instalador](instalador)
