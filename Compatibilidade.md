# Compatibilidade
[Home](home) \> Compatibilidade

### Compatibilidade com as IDEs pascal:
IDE | Versão RAL compatível 
-- | :--:
Delphi | 0.9+
Lazarus | 0.9+
Lazarus Unleashed | 0.12.5rc1+
Oxygene | ---
Blaise FPC | ---

### Compatibilidade geral dos Motores de Dados com o PascalRAL:

Nome | Versão RAL | Server/Client | Versão compatível | Delphi | Lazarus/FPC | Lazarus/Unleashed
-- | -- | -- | -- | -- | -- | --
fpHttp | 0.12+ | S+C | 2.0+ | N/A | 2.0+/3.0+ | [0.1.1.53+](https://github.com/fpc-unleashed/installer/releases/tag/v0.1.1.53)
Indy | 0.12+ | S+C | 10.6.2+ | 7+ | 2.0+/3.0+ | [0.1.1.53+](https://github.com/fpc-unleashed/installer/releases/tag/v0.1.1.53)
mORMot2 | 0.12+ | S+C | [mORMot 2.3 stable+](https://github.com/synopse/mORMot2/releases) | 2009+ | 2.0+/3.0+ | [0.1.1.53+](https://github.com/fpc-unleashed/installer/releases/tag/v0.1.1.53)
NetHttp | 0.12+ | C | XE5+ | XE5+ | N/A | N/A
Sagui | 0.12+ | S | [3.5.2+](https://github.com/OpenSourceCommunityBrasil/PascalRAL/tree/external/libsagui) | 2009+ | 2.0+/3.0+ | [0.1.1.53+](https://github.com/fpc-unleashed/installer/releases/tag/v0.1.1.53)

Legenda:<br>
✔ testado e compatível <br>
❌ testado e incompatível <br>
❔ não testado <br>

### Lista de Compatibilidade dos motores com sistema operacional
<table>
<tr>
<th rowspan="2">Motor</th>
<th colspan="2">Delphi</th>
<th colspan="2">Lazarus</th>
<th colspan="2">Lazarus Unleashed</th>
</tr>
<tr>
<th>Windows</th>
<th>Linux</th>
<th>Windows</th>
<th>Linux</th>
<th>Windows</th>
<th>Linux</th>
</tr>
<tr>
<td>fpHttp</td>
<td>N/A</td>
<td>N/A</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>❔</td>
</tr>
<tr>
<td>Indy</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>❔</td>
<td>❔</td>
</tr>
<tr>
<td>mORMot2</td>
<td>✔</td>
<td>✔ (2.4.14740+)</td>
<td>✔</td>
<td>✔</td>
<td>❔</td>
<td>❔</td>
</tr>
<tr>
<td>NetHttp</td>
<td>✔</td>
<td>✔</td>
<td>N/A</td>
<td>N/A</td>
<td>N/A</td>
<td>N/A</td>
</tr>
<tr>
<td>Sagui</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>❔</td>
<td>❔</td>
</tr>
</table>

### Compatibilidade das bibliotecas JSON com o PascalRAL:
Biblioteca | Delphi | Lazarus | Lazarus Unleashed
--- | :---: | :---: | :---:
DBXJSON | ✔ 2010 ~ XE5 | N/A | N/A 
fpJSON | N/A | ✔ | ❔
lkJSON | ✔ 7 ~ 2009 | N/A | N/A
System.JSON | ✔ XE6+ | N/A | N/A
uJSON | ✔ 7 ~ 2009 | N/A | N/A

### Compatibilidade das bibliotecas de Compressão com o PascalRAL

Biblioteca | Delphi | Lazarus | Lazarus Unleashed
 --- | :---: | :---: | :---:
Facebook ZStd (Lz4) | ✔ | ✔ | ❔
Google brotli (br) | ✔ | ✔ | ❔
