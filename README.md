# CofreFin — download do instalador

Este repositório só hospeda o instalador do **CofreFin** para Windows 10/11 (64 bits). O código-fonte não está aqui.

- Site, preços e documentos legais: https://cofrefin.com.br
- Baixe a versão mais recente em **Releases**: https://github.com/bordinheitor/cofrefin-download/releases/latest
- Teste grátis de 15 dias, sem cadastro e sem cartão. Depois, ative com a chave da licença no próprio app.
- Suporte: suporte@cofrefin.com.br

## Verificar o arquivo

SHA-256 de `CofreFin-Instalador.exe` (v1.1.0):

```
baa52f6c0b3749ee5070e4472638962a0012054753416b451fdcff5786f8325c
```

No PowerShell: `Get-FileHash .\CofreFin-Instalador.exe -Algorithm SHA256`

O instalador ainda não tem assinatura digital, então o Windows pode mostrar o aviso do SmartScreen na primeira execução.
