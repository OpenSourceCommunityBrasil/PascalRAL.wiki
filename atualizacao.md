[Home](home) \> Atualização
# Atualização

## Atenção para as principais mudanças das versões:

### v1.0 -> 1.1
 - Acrescentar o novo libpath no Delphi `$(PascalRAL)\base\plugins; $(PascalRAL)\base\modules`
 - Mudança de assinatura de evento JWT `OnGetToken` e `OnValidate` para `of object` tornou obrigatório o método pertencer a uma classe. Para usar método órfão, utilize os outros eventos `OnGetTokenGen` e `OnValidateGen`