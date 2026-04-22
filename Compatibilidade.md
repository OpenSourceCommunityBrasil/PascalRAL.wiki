# Compatibilidade
[Home](home) \> Compatibilidade

### Compatibilidade geral dos Motores de Dados com o PascalRAL:

Nome | Versão RAL | Server/Client | Delphi | Lazarus | Versão compatível
-- | -- | -- | -- | -- | --
fpHttp | 0.12+ | S+C | N/A | 2.0+ | 2.0+
Indy | 0.12+ | S+C | 7+ | 2.0+ | 10.6.2+
mORMot2 | 0.12+ | S+C | 2009+ | 2.0+ | lts 2.3-8878+
NetHttp | 0.12+ | C | XE5+ | N/A | XE5+
Sagui | 0.12+ | S | 2009+ | 2.0+ | 3.5.2+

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
</tr>
<tr>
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
</tr>
<tr>
<td>Indy</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr>
<tr>
<td>mORMot2</td>
<td>✔</td>
<td>✔ (2.4.14740+)</td>
<td>✔</td>
<td>✔</td>
</tr>
<tr>
<td>NetHttp</td>
<td>✔</td>
<td>✔</td>
<td>N/A</td>
<td>N/A</td>
</tr>
<tr>
<td>Sagui</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr>
</table>

### Compatibilidade das bibliotecas JSON com o PascalRAL:
Biblioteca | Delphi | Lazarus 
--- | :---: | :---: 
DBXJSON | ✔ 2010 ~ XE5 | ❌ 
fpJSON | ❌ | ✔ 
lkJSON | ✔ 7 ~ 2009 | ❌ 
System.JSON | ✔ XE6+ | ❌ 
uJSON | ✔ 7 ~ 2009 | ❌ 

### Compatibilidade das bibliotecas de Compressão com o PascalRAL

Biblioteca | Delphi | Lazarus
 --- | :---: | :---:
Facebook ZStd (Lz4) | ✔ | ✔
Google brotli (br) | ✔ | ✔
