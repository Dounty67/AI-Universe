<p align="center">
  <kbd>🇧🇷&nbsp;Português</kbd> &nbsp;
  <a href="atualizacao-en.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="atualizacao-es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="atualizacao-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="atualizacao-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](../README.md) / Instalação e atualização &nbsp; · &nbsp; [Guia rápido](guia.md)

# Como instalar e atualizar o AI Universe no Windows x64

| Situação | Escolha |
| --- | --- |
| Primeira instalação | [Instalador 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe) |
| Prefiro abrir o programa sem instalar atalhos | [Executável 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe) |
| Já uso o AI Universe 1.x | [Preservar o perfil anterior](#venho-da-versão-1x) |
| Já uso a edição Rust | [Consultar atualizações no app](#como-funciona-o-aviso) |

## Venho da versão 1.x

**A primeira abertura da edição Rust mostra um perfil separado.** A troca do executável preserva a pasta antiga no disco. A versão 2.0.3 não migra automaticamente as conversas, os logins, as configurações nem os backups do GitHub da edição 1.x.

1. Finalize as tarefas em andamento, feche o app e confira se ele saiu da bandeja junto ao relógio.
2. Pressione `Win+R`, cole `%LOCALAPPDATA%\AI-Universe-Dados` e pressione Enter. Guarde uma cópia dessa pasta em um local privado. Guarde os arquivos dos projetos à parte.
3. Abra a 1.4.1 oficial e aguarde a verificação. Se preferir, feche-a e rode o instalador acima. Basta escolher uma das duas formas de atualizar.
4. Na nova edição, configure suas contas. Use **Sincronizadas** para localizar as sessões compatíveis do Codex e Claude Code já existentes no computador.

Para consultar uma conversa da edição anterior, você pode abrir o [executável oficial 1.4.1](https://github.com/Dounty67/AI-Universe/releases/download/v1.4.1/AI-Universe-1.4.1.exe) em outra pasta e adiar o aviso. Não copie arquivos internos da 1.x por cima do perfil Rust.

## Primeira instalação

Abra o instalador. **Instalar** usa a conta atual do Windows, sem exigir uma instalação para todos os usuários. **Personalizar** permite escolher os atalhos. Se o programa estiver aberto, termine seus pedidos e use **Ctrl+Q** para sair antes de tentar novamente.

[![Instalador com as opções Instalar e Personalizar](v2/instalador.png)](v2/instalador.png)

O executável avulso também grava dados em `%LOCALAPPDATA%\AI-Universe-Rust`. Mover apenas o EXE para outro computador não transfere conversas nem credenciais. Para receber atualizações, mantenha o EXE em uma pasta na qual você possa gravar.

## Como funciona o aviso

Com a consulta automática ativa e acesso ao GitHub, o app verifica a versão cerca de 25 segundos após abrir e depois a cada seis horas. Na edição Rust, o aviso aparece apenas se existir uma versão mais recente e **no máximo uma vez a cada 24 horas**, mesmo que você reinicie o aplicativo. Você também pode adiar o lembrete por 24 horas.

- **Na 1.4.1 oficial**, o aviso existente oferece a atualização pelo canal estável. Antes de aceitar, faça a cópia indicada acima. Versões de teste sem esse canal precisam do instalador.
- **Na edição Rust**, use **Configurações → Atualizações** para consultar na hora ou mudar a preferência. Leia as notas e selecione **Baixar atualização**. Depois de salvar o trabalho, escolha **Reiniciar e instalar**.

[![Exemplo do aviso de atualização da edição Rust](v2/atualizacao.png)](v2/atualizacao.png)

*Exemplo da janela com uma próxima versão simulada. A versão disponível está na [página de lançamentos](https://github.com/Dounty67/AI-Universe/releases/latest).*

## Como conferir o download

Compare o SHA-256 do arquivo baixado com a linha de mesmo nome em [SHA256SUMS.txt](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt). Abra o PowerShell na pasta onde salvou o arquivo e execute o comando correspondente.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-Setup-2.0.3.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-2.0.3.exe"
```

Se os valores divergirem, descarte o download e volte à [release oficial](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3). O atualizador Rust verifica a assinatura Ed25519 do manifesto, a origem do pacote, o tamanho e o SHA-256. Essa assinatura é específica do atualizador. O Windows pode mostrar o aviso de editor desconhecido ao abrir o EXE.

## Solução de problemas

| O que aconteceu | O que verificar |
| --- | --- |
| A janela sumiu ao fechar | Clique no ícone da raposa perto do relógio ou abra o atalho. Para sair de vez, use **Ctrl+Q**. |
| A janela voltou preta | Confira se está na versão 2.0.3. Se persistir, anote como reabriu a janela e a escala de tela do Windows. |
| A lista de chats está vazia | Confira a edição e o perfil do Windows. Os arquivos da 1.x e os da edição Rust ficam em pastas diferentes. |
| Não apareceu o aviso | Confira se há versão superior à instalada, se a verificação automática está ativa e se houve adiamento. Na edição Rust, consulte manualmente. |
| O app não reinicia para instalar | Termine chamadas e tarefas, conclua logins ou operações pendentes e confira a gravação na pasta do EXE. |
| Não encontrei uma sessão sincronizada | Confira o perfil do cliente de origem e se o histórico existe neste computador. Abra **Sincronizadas** e atualize a lista. |

Para remover uma instalação, use **Configurações do Windows → Aplicativos → Aplicativos instalados → AI Universe → Desinstalar**. Os dados do perfil ficam no computador.

[Relatar um problema](https://github.com/Dounty67/AI-Universe/issues) · Inclua versão, passos para reproduzir e resultado esperado. Oculte conversas, e-mails, caminhos pessoais, chaves e códigos de acesso das capturas.
