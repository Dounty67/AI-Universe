<p align="center">
  <kbd>🇧🇷&nbsp;Português</kbd> &nbsp;
  <a href="guia-en.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="guia-es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="guia-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="guia-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](../README.md) / Guia rápido &nbsp; · &nbsp; [Instalação e atualização](atualizacao.md)

# Guia do AI Universe para Windows

## Escolha o idioma

Pressione `Ctrl+,` e abra **Geral → Idioma**. Em **Automático**, o AI Universe segue o idioma de exibição do Windows ao iniciar. Se o idioma estiver fora da lista, a interface abre em inglês.

Escolha **Português (Brasil)**, **English** (inglês), **Español** (espanhol), **日本語** (japonês) ou **简体中文** (chinês simplificado). A mudança é imediata e fica salva no perfil. As mensagens antigas e os nomes dos arquivos permanecem como estão.

[![Configurações → Geral → Idioma](v2/idioma-pt.png)](v2/idioma-pt.png)

## Escolha como trabalhar

| Caminho | O que preparar | Quando usar |
| --- | --- | --- |
| **IA local** | Em **Configurações → IA local**, baixe um modelo. Espere a verificação e escolha-o com `Ctrl+M`. | Para experimentar com texto na CPU, inclusive sem conexão após o download. |
| **Codex ou Claude Code** | Instale o cliente correspondente e entre na conta. Abra **Sincronizadas** para localizar conversas deste PC. | Para continuar uma sessão da ferramenta original. |
| **OpenCode** | Configure o cliente, o provedor e o modelo. Confira o acesso à pasta do projeto. | Para analisar arquivos e implementar mudanças com ferramentas compatíveis. |
| **Conexões** | Configure o servidor e as credenciais que ele exigir. | Para usar um serviço compatível ou um servidor local já em execução. |

O programa não inclui assinatura, créditos nem chaves. Os recursos disponíveis dependem do caminho escolhido. Em **Perfil e uso**, verifique a conta e o espaço selecionados. O app mostra cotas e renovação quando o provedor informa esses dados. Um saldo ausente não significa uso ilimitado.

## Faça um primeiro teste

Para explorar arquivos, abra uma pasta conhecida com `Ctrl+O`, escolha um agente com acesso de leitura, como o OpenCode, e crie um chat. Se estiver usando o modelo local integrado, cole o texto que quer analisar diretamente na conversa.

> Explique como este projeto inicia. Cite os arquivos de entrada e proponha um teste simples. Não modifique nada.

Confira as fontes no **Resumo**. Para uma mudança pequena, escolha **Construir** se estiver disponível. Peça uma alteração em um arquivo e abra **Alterações** para comparar as linhas antes de aceitar o resultado.

[![Conversa com a lista de fontes e agentes no Resumo](v2/conversa.png)](v2/conversa.png)

A revisão pode incluir mudanças feitas por outra ferramenta enquanto o agente trabalhava. Arquivos ocultos, pastas geradas e projetos grandes podem ficar parcialmente fora da comparação. Confira o Git antes de restaurar qualquer arquivo.

## Retome uma conversa

1. Pressione `Ctrl+U`. Filtre por **Codex** ou **Claude Code** e procure pelo nome do projeto. O app lê os históricos locais compatíveis daquele perfil.
2. Abra o chat. As mensagens mais recentes chegam primeiro. Com a sincronização ligada, os blocos anteriores carregam em segundo plano. Use **Carregar mensagens anteriores** se ainda houver trechos pendentes.
3. Clique no botão de destino acima do campo de mensagem. Você pode voltar a ele para mudar a escolha.

| Destino | Onde a resposta fica |
| --- | --- |
| **Sessão original** | No histórico do cliente de origem, com a conta e a cota dele. Evite enviar na mesma sessão em duas janelas ao mesmo tempo. |
| **Cópia no AI Universe** | Em uma conversa separada, com a IA que você escolher. Revise o contexto a compartilhar antes de enviar. |
| **Perguntar sempre** | Você decide a cada envio. |

Se aparecer **Conferir envio**, use **Atualizar histórico** antes de repetir o pedido. A resposta pode ter sido registrada na origem mesmo se a conexão falhou. A sincronização local não recupera automaticamente chats que estejam apenas no site de um provedor.

## Raciocínio e anexos

Abra **Raciocínio** ao lado do seletor de IA. Quando disponível, **Fast** aparece no topo e pode consumir mais cota. No Codex, trocar o nível ou alternar Fast no mesmo modelo mantém o acesso da conversa.

Use **+** ou arraste arquivos de texto UTF-8. No Codex e no OpenCode com leitura local, cada arquivo pode ter até **32 MiB** e o conjunto até **64 MiB**. As cópias temporárias de arquivos grandes ficam disponíveis durante o pedido. Outras conexões recebem até **4 MiB** de texto anexado, conforme o limite do modelo.

Clique em uma miniatura para abrir a foto ou o vídeo que a IA analisou. A prévia depende da confirmação da leitura e do arquivo local.

## Skills e subagentes

- **Skills** reúne instruções reutilizáveis. Veja a origem e os requisitos antes de instalar. Uma skill ativa fica disponível nos chats compatíveis. Para desligá-la, use a lista **Ativas**. Digite `/` e parte do nome para pedir uma skill específica.
- **Skills → Atualizações** controla a biblioteca. Escolha atualização automática, só verificação ou desligue a consulta. Uma instalação local modificada precisa de revisão antes da troca.
- **Subagentes** dividem tarefas compatíveis. O modo automático pode decidir trabalhar sozinho. No Resumo de cada chat, abra a lista e selecione um agente para consultar os detalhes que a origem registrou. Quanto maior a equipe, maior pode ser o consumo da conta.

## Controle o contexto e a fila

Em **chats locais e cópias**, espere a resposta terminar e a fila esvaziar. Digite `/contexto` para consultar o uso do histórico e ajustar o limite de compactação automática. O padrão é **80%**. Essa porcentagem mede o espaço ocupado no envio que o app prepara. A contagem de tokens varia por modelo.

Quando o app encurta o histórico no envio, aparece **Conversa otimizada**. Passe o ponteiro sobre o aviso para comparar o tamanho do texto em bytes antes e depois.

Use `/compactar` para encurtar o contexto antigo no próximo envio. Os dois últimos turnos ficam completos e as mensagens continuam no histórico. Use `/expandir` para restaurar o contexto e `/contexto` para reativar a compactação automática, se desejar. Na **sessão original** de uma conversa sincronizada, o Codex ou o Claude Code controla o contexto.

Em **Configurações → Geral → Enquanto a IA responde**, **Aguardar** mantém o próximo pedido na fila. Edite ou descarte a mensagem antes de ela sair. **Redirecionar** solicita a interrupção e envia após a execução anterior encerrar. O modo Persistent redireciona sem mostrar a fila. Interromper uma execução preserva o que ela já gravou.

## Dados e permissões

- **Somente leitura** é o ponto de partida nas sessões originais. No OpenCode, **Analisar** segue as permissões configuradas pelo cliente. Um modo de planejamento, sozinho, não isola processos.
- **Acesso total** permite executar comandos, usar a rede e alterar ou excluir arquivos inclusive fora do projeto. Confirme apenas em uma conversa de confiança. A escolha sobrevive a uma reinicialização no mesmo contexto. O OpenCode pode aplicar Acesso total a novas conversas se você marcou **Lembrar para todos os chats do OpenCode**. Para revogar, interrompa a tarefa e selecione um modo mais restrito junto ao botão **+**.
- **Perfil local** fica em `%LOCALAPPDATA%\AI-Universe-Rust`. Conversas e rascunhos podem conter dados privados. Ao usar um serviço externo, o pedido, o contexto escolhido, os anexos e os resultados de ferramentas podem chegar a ele. Revise também as instruções das skills antes de enviar.
- **Exportar** salva texto em Markdown para leitura ou JSON para **Projetos → Importar conversa**. Guarde anexos, arquivos do projeto e históricos externos separadamente. O JSON do chat não substitui um backup completo do perfil.

## Novidades da versão

Clique no **ícone de brilho ao lado de Contas e login**. Ele abre o resumo da versão instalada mesmo sem internet. Para conferir se existe uma versão nova, clique em **Atualizações** nessa janela.

[![Novidades do AI Universe](v2/novidades.png)](v2/novidades.png)

## Atalhos

| Ação | Teclas |
| --- | --- |
| Novo chat · buscar conversas | `Ctrl+N` · `Ctrl+K` |
| Abrir pasta · escolher IA | `Ctrl+O` · `Ctrl+M` |
| Sincronizadas · Resumo | `Ctrl+U` · `Ctrl+L` |
| Aceitar sugestão · listar comandos | `Tab` · `/` |
| Enviar · inserir nova linha | `Enter` · `Shift+Enter` |
| Interromper · sair do aplicativo | `Esc` · `Ctrl+Q` |

Por padrão, **X** recolhe o app para a bandeja. Ele continua trabalhando. Para voltar, clique no ícone junto ao relógio ou abra o atalho outra vez. Para mudar essa preferência, abra **Configurações → Geral → Continuar em segundo plano**.

[Instalação e solução de problemas](atualizacao.md) · [Página inicial](../README.md)
