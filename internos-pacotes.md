# Internos: Pacotes do Delphi e do DPM 🚧
[Home](home) > [Guia de contribuição](guia-contribuicao#internos) \> Internos: Pacotes

Para quem cria ou muda um pacote do RAL no Delphi: como as pastas por versão e os pacotes do
DPM ficam em dia com o pacote que se edita. Quem só instala lê
[Instalação no Delphi](instalacao_delphi) e [Instalação pelo DPM](instalacao-dpm).

Conteúdo da versão 2.0, ainda em desenvolvimento (branch `2.0`).

## Uma pasta por Delphi, um mestre

`pkg/Delphi` tem uma pasta por versão do Delphi, com o nome que o DPM usa
(`D$compilershortversion$`: `DXE2`, `D104`, `D120`, `D130`...). Duas IDEs na mesma máquina
compartilhando os mesmos `.dpk` brigavam pelas mesmas `.dcu` e `.bpl`; com uma pasta cada, a
`.bpl` leva o sufixo da versão (`{$LIBSUFFIX '370'}`, escrito por extenso, nunca `AUTO`, que não
funciona em toda versão) e as `.dcu` vão para `compiled\D<versão>`.

**Só `pkg/Delphi/D130` se edita** (à mão ou pela IDE 13). As outras pastas são geradas pela
ferramenta `.agents/tools/pkgversions` a partir do mestre e da tabela de versões dela, que
muda só o que é da versão: o `{$LIBSUFFIX}`, o `ProjectVersion`, a pasta de saída, as
plataformas que aquele Delphi não tem, e deixa de fora o pacote que não existe nele (FireDAC,
LiveBindings, NetHttp, XSocket, Android). Os sufixos da tabela são os mesmos do instalador
(`DelphiProdutos`), e a ferramenta confere isso.

O `ProjectVersion` do mestre é 20.4: o DPM deduz o Delphi desse número e lê 20.0 a 20.3 como
Delphi 12.

## Um pacote DPM por pacote de runtime

`pkg/DPM/<id>.dspec` descreve um pacote do DPM (`OpenSourceCommunityBrasil.PascalRAL` e
`OpenSourceCommunityBrasil.PascalRAL.<Categoria>.<Item>`): o pacote de runtime, o `...Dsgn`
dele no `design:`, os fontes que viajam e as dependências. O formato e os comandos de
empacotar estão em `pkg/DPM/README.md`. O que não é óbvio:

- **O DPM compila sem o *library path* da IDE e sem o `DCC_UsePackage` do `.dproj`.** Só acha
  o que vem com o Delphi e o que está em outro pacote DPM. Por isso todo pacote da IDE que uma
  unit usa (Indy, FireDAC, `dbrtl`, `inet`, `vcl`, `designide`) tem de estar no `requires` do
  `.dpk`: fora dele, a unit entra **dentro** da `.bpl` do RAL (o aviso W1033), e a IDE depois
  recusa a `.bpl` que repete uma unit dela.
- **Cada id cai numa pasta própria do cache.** Todo `{$I}` (o `src/core/PascalRAL.inc` em
  todos), todo `.dfm` e toda pasta relativa do `DCC_UnitSearchPath` precisa estar no `source`
  do próprio spec, e cada entrada do `source` mantém a pasta (`dest` = a pasta do arquivo),
  para os caminhos relativos do `.dpk` continuarem valendo.
- **O `requires` vira `dependencies`, um para um**, com `version: $version$` (todos os ids
  andam juntos). O Indy entra como `version: bundled`: não baixa nada e usa o da IDE.
- **`targetPlatforms` só com o que compilou.** Um Delphi ou uma plataforma só entra no spec
  depois de o pacote compilar ali, e um id nunca declara o que uma dependência dele não tem.
- O pacote que não pode ir para o DPM (biblioteca de terceiro sem pacote no DPM, uniGUI, só
  Android) fica na lista `cOutside` do `dpmcheck`, com o motivo.

## O caminho de uma mudança

1. Mude o pacote em `pkg/Delphi/D130` (a regra de cada pasta e nome está em
   `.agents/skills/ral-packages`).
2. Rode `pkgversions` (na raiz do repositório): gera as outras pastas. Depois
   `pkgversions -check`, que tem de sair limpo; ele acusa uma cópia editada à mão ou deixada
   para trás, e um caminho absoluto no mestre.
3. Ajuste o `.dspec` do pacote em `pkg/DPM` (pacote novo: copie o spec mais parecido).
4. Rode `dpmcheck`: ele compara cada spec com o mestre e roda o `pkgversions -check`. Tem de
   sair limpo. Acusa pacote sem spec, unit, include, `.dfm` ou pasta fora do `source`,
   `requires` sem a dependência (e dependência sobrando), unit que usa outro pacote que o
   `requires` não traz, e compilador declarado sem o pacote na pasta da versão.
5. Para provar de ponta a ponta: `dpmcheck -pack=<pasta do feed>` empacota todos os specs com o
   `dpm pack`, na versão do `RALVERSION`, e confere que nenhum `.dpkg` saiu vazio ou sem as
   units do pacote. Depois `dpm install` de um id num projeto de teste, pelo feed local
   ([Feed local](instalacao-dpm#feed-local)).
6. Comite o mestre, as cópias e os specs juntos.

As duas ferramentas são programas Pascal em `.agents/tools` (compilam no Delphi e no FPC). O
`dpmcheck` procura o `pkgversions` ao lado dele (ou `--pkgversions=`), e o `-pack=` procura o
`dpm` no `PATH` (ou `--dpm=`). Ele empacota numa pasta do `%TEMP%` e copia para o feed: algumas
versões do DPM não gravam o `.dpkg` num disco mapeado.

## Publicar

Quem publica é o dono do projeto, com a chave da organização no delphi.dev:
`dpm push <arquivo>.dpkg -source=delphi.dev -skipDuplicate` para cada `.dpkg` do feed. Um id
numa versão publicada não muda mais: uma correção é uma versão nova.

## Veja também
- [Instalação pelo DPM](instalacao-dpm)
- [Instalação no Delphi](instalacao_delphi)
- [Guia de contribuição](guia-contribuicao)
