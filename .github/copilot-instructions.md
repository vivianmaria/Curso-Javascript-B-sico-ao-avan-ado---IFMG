## Instruções rápidas para agentes de codificação

Este repositório é mínimo e contém apenas uma página HTML de aulas: `aulajs.html`.

Objetivo do agente:
- Ajudar a editar e enriquecer `aulajs.html` com exemplos de JavaScript, recursos estáticos, ou arquivos adicionais (CSS/JS).  Priorize mudanças claras e seguras que preservem o HTML existente.

Pontos importantes detectáveis no repositório:
- Arquivo principal: `aulajs.html`. Atualmente contém um `<script></script>` vazio — é o lugar esperado para exemplos in-line.
- Não há build scripts, package.json, ou testes — mudanças devem permanecer simples e funcionar abrindo o HTML no navegador.

Regras práticas para sugestões e commits:
- Prefira adicionar novos arquivos em vez de alterar muito o HTML existente quando for possível (ex.: criar `scripts/` ou `styles/`). Referencie-os com caminhos relativos no HTML.
- Quando inserir código JavaScript, mantenha-o auto-contido e sem dependências externas, a menos que o usuário solicite adicionar bibliotecas (nesse caso, proponha usar um gerenciador como npm e um `package.json`).
- Para alterações visuais, crie `styles/` com CSS e linke em `aulajs.html` em vez de inline style, salvo se a alteração for um exemplo rápido.
- Sempre que adicionar recursos, atualize o arquivo README.md (se existir) ou crie um README curto explicando como abrir/testar (abrir no navegador ou usar um servidor simples).

Exemplos de tarefas que o agente pode executar imediatamente:
- Injetar um exemplo de manipulação DOM no `<script>` que registra eventos no console.
- Mover um bloco de script inline para `scripts/main.js` e atualizar `aulajs.html`.
- Adicionar um `styles/main.css` e demonstrar estilos básicos para o conteúdo.

Limitações e suposições:
- Não existe pipeline de build/empacotamento detectado; portanto, não altere a estrutura do projeto para exigir ferramentas externas sem pedir permissão.
- Assume-se que o usuário testa localmente abrindo `aulajs.html` no navegador (ou usando `npx http-server` se preferir um servidor estático).

Quando pedir esclarecimentos ao usuário:
- Se a tarefa envolve dependências (React, bundlers, frameworks), pergunte se deseja migrar para um projeto com `package.json` e automações.
- Se o usuário quer um fluxo de deployment, pergunte o alvo (GitHub Pages, Netlify, etc.) antes de adicionar configs.

Referências de arquivos-chave:
- `aulajs.html` — ponto de entrada e único arquivo com conteúdo.

Se adicionar novos arquivos, siga convenções simples: `scripts/*.js`, `styles/*.css`, `assets/*`.

Fim.
