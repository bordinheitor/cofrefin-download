# CofreFin — download oficial

Este repositório distribui o instalador do CofreFin para Windows. O código do aplicativo é privado.

## CofreFin 1.5.0 para Windows 10 e 11 x64

[**Baixar o instalador para Windows x64 (MSI, 39,5 MB)**](https://github.com/bordinheitor/cofrefin-download/raw/refs/tags/v1.5.0/CofreFin-1.5.0-x64.msi)

Use o link acima. Os arquivos ZIP e TAR gerados pelo GitHub são cópias do repositório de distribuição.

Após instalar, abra **CofreFin Desktop** pelo menu Iniciar. O período de teste é de 15 dias, sem cartão.

### Experimente com dados fictícios

- **Pessoal** — abra a demonstração de outubro de 2026 e pergunte “Paguei algo duas vezes?”. Compare os dois débitos antes de concluir se houve duplicidade.
- **Empresa** — pergunte “Quanto entrou em vendas?” e veja a diferença entre entradas, transferências, aportes e vendas. Confira os recebimentos em aberto.
- A revisão de categorias considera a conta e o perfil. Você decide quais sugestões aplicar. Os cálculos são locais. Para usar o modelo de IA, faça o download opcional de aproximadamente 2,5 GB em Configurações.

### Antes de atualizar

Feche o app e guarde um backup criptografado e uma cópia da pasta `%LOCALAPPDATA%\CofreFin`. Abra o MSI na mesma conta do Windows. A instalação MSI 1.4.x é atualizada pelo novo pacote. Caso venha do antigo EXE ou da Store, mantenha a instalação anterior até conferir o cofre, a licença e os anexos. Abra uma versão por vez. Evite abrir um cofre já atualizado com uma versão antiga.

### Verificar o arquivo

O MSI de distribuição direta ainda está sem assinatura digital. O Windows pode exibir um aviso. Mantenha as proteções do sistema ativas. Para comparar o SHA-256, no PowerShell aberto na pasta do download execute

```powershell
Get-FileHash .\CofreFin-1.5.0-x64.msi -Algorithm SHA256
```

```
07d7e46581f72f7233591161ddc453c3ddcf810203286bd9c63fcf1a86a34c8b
```

Se o resultado for diferente, não execute o instalador. Em caso de dúvida, fale com suporte@cofrefin.com.br.

[Site oficial](https://cofrefin.com.br/) · [Política de privacidade](https://cofrefin.com.br/privacidade) · [Licença](https://cofrefin.com.br/termos)

[Versões anteriores](https://github.com/bordinheitor/cofrefin-download/releases)
