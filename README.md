<div align="center">
  <h1>🗓️ MeuCantinho.com</h1>
  <p><strong>Agenda & ideias</strong> — organizador pessoal em estilo caderno artesanal com calendário mensal, post-its, listas de tarefas e anotações livres.</p>
</div>

<hr>

<details open>
  <summary><strong>Sobre o projeto</strong></summary>
  <p>
    O <strong>MeuCantinho.com</strong> (<em>Meu Calendário • Organizador</em>) é uma aplicação web em HTML, CSS e JavaScript puro com visual de papel e caderno pautado. Todos os dados são salvos localmente no navegador via <code>localStorage</code>, sem necessidade de backend.
  </p>
</details>

<h2>Funcionalidades</h2>
<ul>
  <li><strong>Calendário interativo:</strong> navegação entre meses, atalho <strong>Hoje</strong>, destaque do dia atual e da data selecionada, com visualização de até 3 mini post-its por célula (e contador <code>+N mais</code> quando houver excedente).</li>
  <li><strong>Post-its por dia:</strong> criação pelo painel lateral ou por modal (duplo clique em qualquer dia), escolha de cor (azul, rosa, amarelo ou verde), horário opcional e exclusão individual.</li>
  <li><strong>Notificações do navegador:</strong> solicitação de permissão e verificação automática a cada 15 segundos para disparar alertas de lembretes do dia atual.</li>
  <li><strong>Tarefas semanais e mensais:</strong> listas com checkbox de conclusão, contador de progresso (<code>concluídas/total</code>) e remoção de itens.</li>
  <li><strong>Anotações livres:</strong> bloco de texto com aparência de caderno pautado e salvamento automático ao digitar.</li>
  <li><strong>Painel retrátil:</strong> botão <em>Meu caderno</em> para recolher ou expandir a coluna lateral.</li>
</ul>

<h2>Estrutura de arquivos</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Arquivo</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>index.html</code></td>
      <td>Estrutura da barra superior, grade do calendário, painel lateral de anotações, toast e modal de lembrete.</td>
    </tr>
    <tr>
      <td><code>style.css</code></td>
      <td>Estilos em paleta quente (<code>#f9eec9</code> e <code>#f9b768</code>), tipografia manuscrita, post-its rotacionados e layout responsivo.</td>
    </tr>
    <tr>
      <td><code>script.js</code></td>
      <td>Renderização do calendário, gerenciamento de post-its/tarefas/notas, persistência no <code>localStorage</code> e notificações.</td>
    </tr>
  </tbody>
</table>

<h2>Armazenamento local (<code>localStorage</code>)</h2>
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Chave</th>
      <th>Conteúdo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>calendarReminders</code></td>
      <td>Lista de post-its com <code>id</code>, texto, horário, cor e data.</td>
    </tr>
    <tr>
      <td><code>weeklyTasks</code></td>
      <td>Lista de tarefas semanais.</td>
    </tr>
    <tr>
      <td><code>monthlyTasks</code></td>
      <td>Lista de tarefas do mês.</td>
    </tr>
    <tr>
      <td><code>freeNotes</code></td>
      <td>Texto da área de anotações livres.</td>
    </tr>
    <tr>
      <td><code>sentNotifications</code></td>
      <td>IDs de lembretes que já dispararam notificação.</td>
    </tr>
  </tbody>
</table>

<h2>Como executar</h2>
<ol>
  <li>Baixe ou clone o repositório mantendo <code>index.html</code>, <code>style.css</code> e <code>script.js</code> na mesma pasta.</li>
  <li>Abra <code>index.html</code> no navegador (para testar notificações sem restrições, recomenda-se usar um servidor local como Live Server ou <code>npx serve</code>).</li>
</ol>

<h2>Notas técnicas</h2>
<ul>
  <li>Fontes carregadas via Google Fonts: <em>Englebert</em> e <em>Neucha</em>.</li>
  <li>Layout adaptado para desktop, tablet e telas menores (<code>980px</code>, <code>760px</code> e <code>390px</code>).</li>
  <li>Escapa caracteres HTML (<code>escapeHTML</code>) antes de exibir textos inseridos pelo usuário.</li>
</ul>
```[cite: 4, 5, 6]
