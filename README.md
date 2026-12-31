<div align="center">
  <img src="docs/v2/universo.png" alt="AI Universe" width="100%">
</div>

<p align="center">
  <strong>🌐 AI Universe disponível em 5 idiomas</strong><br>
  <kbd>🇧🇷&nbsp;Português</kbd> &nbsp;
  <a href="docs/english.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="docs/es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="docs/ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="docs/zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

<div align="center">
  <h3>Suas IAs e seus projetos em uma só janela</h3>
  <p>Sincronize as conversas locais do <strong>Codex</strong> e do <strong>Claude Code</strong>, troque de IA e revise as mudanças arquivo por arquivo.</p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2"><img src="https://img.shields.io/github/v/release/Dounty67/AI-Universe?style=for-the-badge&amp;label=Vers%C3%A3o&amp;labelColor=2c213c&amp;color=d1a6ff" height="28" alt="Versão 2.0.2"></a>
    <a href="docs/atualizacao.md"><img src="https://img.shields.io/badge/Interface-100%25%20Rust-ff91ba?style=for-the-badge&amp;logo=rust&amp;logoColor=ffffff&amp;labelColor=2c213c" height="28" alt="Interface 100% Rust"></a>
    <a href="https://github.com/Dounty67/AI-Universe/releases"><img src="https://img.shields.io/github/downloads/Dounty67/AI-Universe/total?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff&amp;labelColor=2c213c&amp;color=ffae66&amp;label=Downloads&amp;cacheSeconds=300" height="28" alt="Downloads de todos os arquivos e versões"></a>
  </p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/AI-Universe-Setup-2.0.2.exe"><img src="docs/v2/instalar.svg" height="46" alt="Baixar instalador"></a>
    &nbsp;
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/AI-Universe-2.0.2.exe"><img src="docs/v2/avulso.svg" height="46" alt="EXE avulso"></a>
    <br>
    <sub>Windows x64 &nbsp; · &nbsp; Instalador de 22,2 MiB &nbsp; · &nbsp; Uso pessoal e interno gratuito</sub>
  </p>
</div>

<p align="center">
  <a href="docs/guia.md"><strong>Guia rápido</strong></a> &nbsp; · &nbsp;
  <a href="docs/atualizacao.md"><strong>Instalação e atualização</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2"><strong>Notas da versão</strong></a>
</p>

## ✨ O que mudou na 2.0.2

- Escolha modelos do Codex direto no seletor.
- Abra prévias do OpenCode no navegador do AI Universe.
- Veja no chat as imagens que o OpenCode abriu no projeto.
- Escolha quais skills podem se atualizar sozinhas.

## 🧭 Por dentro do AI Universe

| 🧑‍🤝‍🧑 Até 200 subagentes em um chat | 🔑 Suas contas por provedor |
| :--- | :--- |
| No **Codex**, ajuste o limite no ícone de pessoas, tanto na sessão original quanto na cópia. Experimente pedir “Use 5 subagentes para revisar estes módulos e reunir os resultados”. | Em **Contas e login**, instale os clientes que faltam com o WinGet, adicione contas e selecione qual usar no Codex, no Claude Code ou pelo OpenCode. |

O limite controla quantos subagentes o Codex pode usar ao mesmo tempo. A quantidade efetiva depende da tarefa, do cliente e do serviço. Cada subagente pode consumir cota adicional.

## ✨ O que mudou na versão 2.0.1

**🔄 Sincronização automática com Codex e Claude Code**<br>
Pressione `Ctrl+U` para encontrar as conversas do **ChatGPT via Codex** e do **Claude Code** salvas neste PC. As novas mensagens aparecem em **Sincronizadas** sem precisar importar o histórico de novo.

**🦊 Uma conversa, duas formas de continuar**<br>
Responda na sessão original ou crie uma cópia com o contexto recente. Na cópia, experimente outro provedor pelo **OpenCode** ou escolha um **modelo local**. A conversa original fica intacta.

**⚡ Interface e instalador 100% em Rust**<br>
O instalador ficou **36% menor** que o da versão 1.4.1. O download passou de **34,4 para 22,1 MiB**. Você pode abrir o app sem instalar Python, Node.js ou Electron.

**🌐 Cinco idiomas**<br>
O AI Universe acompanha o idioma do Windows. Em **[Configurações → Geral → Idioma](docs/guia.md#escolha-o-idioma)**, escolha **Português (Brasil)**, **English**, **Español**, **日本語** ou **简体中文**.

> [!IMPORTANT]
> **Já usa a versão 1.x?** A edição Rust começa com um perfil separado. Seus chats antigos ficam no PC, sem migração automática. [Veja o que guardar antes de atualizar](docs/atualizacao.md#venho-da-versão-1x).

[![O AI Universe em ação, do chat à revisão dos arquivos, ao Workshop e aos temas](docs/v2/demonstracao.gif)](docs/guia.md)

<p align="center"><sub>Do pedido à revisão no projeto de exemplo Atlas. Clique na demonstração para abrir o guia.</sub></p>

## 🔎 Explore o AI Universe

| 💬 **Conversas e subagentes** | 🧑‍💻 **Revisão por arquivo** |
| :--- | :--- |
| [![Conversa e subagentes do projeto](docs/v2/conversa.png)](docs/v2/conversa.png) | [![Comparação das linhas alteradas](docs/v2/revisao.png)](docs/v2/revisao.png) |
| Abra o **Resumo** com `Ctrl+L`. Veja quem está trabalhando neste chat e clique em um agente para ler o resultado. | Confira as linhas adicionadas e removidas. Selecione um arquivo para entender a mudança antes de continuar. |
| **🧩 Workshop de skills** | **🌗 Aparência** |
| [![Biblioteca de skills](docs/v2/skills.png)](docs/v2/skills.png) | [![Cores e preferências da interface](docs/v2/aparencia.png)](docs/v2/aparencia.png) |
| Instale uma vez e use nos chats compatíveis. Digite `/` para chamar uma skill ou desative-a em **Ativas**. | Escolha seu tema e ajuste as cores, o tamanho do texto e o movimento da interface. |

<p align="center"><sub>Capturas do aplicativo com dados de exemplo. Clique em uma imagem para ampliar.</sub></p>

## 🚀 Experimente no seu projeto

1. **Escolha um agente** com `Ctrl+M`. Para explorar uma pasta, use um agente que possa ler arquivos, como o **OpenCode** configurado para o projeto.
2. **Abra a pasta** com `Ctrl+O` e crie uma conversa com `Ctrl+N`. Experimente pedir ao agente que leia o projeto.

   > Por onde começo a ler este projeto? Mostre os arquivos mais importantes e sugira um teste simples, sem alterar nada.

3. **Confira as fontes** no **Resumo**. Abra os arquivos citados para acompanhar a explicação. Antes de permitir edições, [confira o que cada nível de acesso permite](docs/guia.md#dados-e-permissões).

**Prefere testar com um texto?** Baixe um modelo em **Configurações → IA local** e cole um trecho no chat. O modelo integrado funciona sem internet após o download e recebe apenas texto.

## 💡 Dúvidas rápidas

<details>
<summary><strong>Quais conversas aparecem em Sincronizadas?</strong></summary>

A busca automática começa ligada e lê os históricos locais do Codex e do Claude Code. Conversas que só existem nos sites do ChatGPT ou do Claude ficam fora da lista. Para responder na sessão original, entre na conta pelo cliente correspondente. [Veja como escolher o destino](docs/guia.md#retome-uma-conversa).

</details>

<details>
<summary><strong>Posso continuar escrevendo enquanto uma IA trabalha?</strong></summary>

Sim. Em **Configurações → Geral → Enquanto a IA responde**, escolha se a próxima mensagem deve aguardar na fila ou redirecionar a tarefa. Você pode editar ou apagar um pedido enquanto ele aguarda. O modo Persistent redireciona diretamente. [Veja como funciona a fila](docs/guia.md#controle-o-contexto-e-a-fila).

</details>

<details>
<summary><strong>Quanto custa usar? Onde vejo minhas cotas?</strong></summary>

O aplicativo é gratuito para uso pessoal ou interno. Os provedores podem cobrar pelo uso ou exigir uma assinatura. Em **Perfil e uso**, escolha a conta e o espaço para consultar os limites e as datas de reposição que o serviço informar. Você também pode usar um modelo local compatível.

</details>

<details>
<summary><strong>Qual arquivo devo baixar? Como recebo novidades?</strong></summary>

Use o instalador para criar atalhos ou abra o EXE avulso. As duas opções são para Windows x64. O navegador integrado usa o WebView2 sob demanda.

| Download | [1.4.1](https://github.com/Dounty67/AI-Universe/releases/tag/v1.4.1) | [2.0.1](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2) |
| --- | ---: | ---: |
| Instalador | 34,4 MiB | **22,1 MiB** |
| Executável avulso | 22,5 MiB | 27,1 MiB |

Clique no **brilho** ao lado de **Contas e login** para ler as novidades. Com a verificação automática ligada, a edição Rust avisa no máximo uma vez a cada 24 horas e só quando existe uma versão mais recente. [Instalação e atualização](docs/atualizacao.md).

[![Prévia do instalador](docs/v2/instalador.png)](docs/atualizacao.md)

</details>

---

<div align="center">
  <img src="docs/v2/icone.png" width="54" alt="">
  <p><a href="https://github.com/Dounty67/AI-Universe/issues"><strong>Relatar um problema</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/SHA256SUMS.txt">Verificar downloads</a> &nbsp; · &nbsp; <a href="LICENSE">Licença</a> &nbsp; · &nbsp; <a href="docs/AVISOS.txt">Avisos de terceiros</a></p>
  <sub>© 2026 Dounty67. Todos os direitos reservados.</sub>
</div>
