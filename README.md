<div align="center">
  <img src="docs/v2/icone.png" width="92" alt="">
  <h1>AI Universe</h1>
  <p>Converse com várias IAs, retome projetos e revise o que mudou em um só lugar.</p>
  <p><strong>2.0.1</strong> &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; Rust + egui</p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/AI-Universe-Setup-2.0.1.exe"><strong>Baixar instalador para Windows</strong></a>
    &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/AI-Universe-2.0.1.exe">Executável avulso</a>
    &nbsp; · &nbsp; <a href="docs/english.md">English</a>
  </p>
</div>

> [!IMPORTANT]
> **Já usa a versão 1.x?** A edição Rust começa com um perfil separado. Suas conversas antigas permanecem no computador. [Veja o que guardar antes de atualizar](docs/atualizacao.md#venho-da-versão-1x).

[![Demonstração do AI Universe passando pelo chat, pela revisão de alterações, pelo Workshop e pela aparência](docs/v2/demonstracao.gif)](docs/guia.md)

**[Primeiros passos](docs/guia.md)** · **[Instalação e atualização](docs/atualizacao.md)** · **[Notas da versão](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.1)** · **[Relatar um problema](https://github.com/Dounty67/AI-Universe/issues)**

## Comece por uma conversa

1. **Escolha a IA** com `Ctrl+M`. Conecte uma conta em **Contas e login** ou baixe um modelo em **Configurações → IA local**.
2. **Abra a pasta** do projeto com `Ctrl+O`. Para experimentar em modo de leitura, peça uma explicação sobre a estrutura do projeto.
3. **Abra o Resumo** com `Ctrl+L` para ver as fontes, os subagentes desta conversa e os arquivos alterados. Clique em um arquivo para conferir o que mudou.

| Quero… | Onde encontro |
| --- | --- |
| Continuar um chat do Codex ou do Claude Code | **Sincronizadas** · `Ctrl+U` |
| Usar outra IA sem alterar a conversa original | **Escolher destino → Cópia no AI Universe** |
| Ensinar um fluxo de trabalho à IA | **Skills → Workshop** |
| Controlar o tamanho do histórico enviado | Digite `/contexto` no chat |
| Consultar contas, créditos e cotas informadas pelo provedor | **Perfil e uso** |
| Ver o que mudou nesta versão | [Ícone de brilho ao lado de **Contas e login**](docs/v2/novidades.png) |

## Veja o projeto por dentro

| [![Conversa e resumo do trabalho](docs/v2/conversa.png)](docs/v2/conversa.png) | [![Revisão de arquivos e diferenças](docs/v2/revisao.png)](docs/v2/revisao.png) |
| :--- | :--- |
| **Conversa** · Acompanhe as tarefas de cada chat. | **Revisão** · Compare alterações por arquivo e por linha. |
| [![Workshop de skills](docs/v2/skills.png)](docs/v2/skills.png) | [![Preferências de aparência](docs/v2/aparencia.png)](docs/v2/aparencia.png) |
| **Skills** · Instale uma vez e gerencie na biblioteca. | **Aparência** · Ajuste o tema e a leitura da interface. |

*Telas reais do aplicativo com projeto, conversa e conta de demonstração. Clique para ampliar.*

## Uma interface nativa para Windows

A interface principal do chat é **100% Rust**, desenhada com egui. O instalador também é nativo. Você pode abrir o chat sem instalar Python, Node.js ou Electron. O navegador integrado usa o WebView2 do Windows sob demanda. Modelos locais são downloads opcionais.

O download do **instalador ficou 36% menor**. Compare os arquivos publicados para Windows x64.

| Download | [1.4.1](https://github.com/Dounty67/AI-Universe/releases/tag/v1.4.1) | [2.0.1](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.1) |
| --- | ---: | ---: |
| Instalador | 34,4 MiB | **22,1 MiB** |
| Executável avulso | 22,5 MiB | 27,1 MiB |

[![Instalador do AI Universe para Windows](docs/v2/instalador.png)](docs/atualizacao.md)

O aplicativo é gratuito para uso pessoal ou interno. Serviços de IA podem consumir créditos ou exigir assinatura e ferramentas próprias. Antes de enviar, confira o modelo, os anexos e o acesso concedido. [Entenda o que sai do computador](docs/guia.md#dados-e-permissões).

---

© 2026 Dounty67. Todos os direitos reservados. Este repositório distribui os executáveis oficiais e a documentação. [Licença de uso](LICENSE) · [Avisos de terceiros](docs/AVISOS.txt) · [Verificar downloads](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/SHA256SUMS.txt)
