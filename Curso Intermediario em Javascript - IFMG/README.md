# Aula JS 02 - Eventos de DOM

Este projeto demonstra a utilização de eventos do DOM (`input` e `change`) para criar interatividade em tempo real com elementos de um formulário.

## 📜 Descrição

A página contém um campo de texto (`<input>`) onde o usuário pode digitar seu nome. O JavaScript captura a interação do usuário de duas formas:

1.  **Evento `input`**: Conforme o usuário digita, um parágrafo na tela é atualizado em tempo real mostrando o texto que está sendo inserido.
2.  **Evento `change`**: Quando o usuário termina de digitar e clica fora do campo, um `alert` é disparado com uma mensagem de boas-vindas.

## 🚀 Conceitos Abordados

- Seleção de elementos com `document.getElementById`.
- Adição de "ouvintes de eventos" com `addEventListener`.
- Diferença entre os eventos `input` (dispara a cada alteração) e `change` (dispara ao perder o foco).
- Atualização de conteúdo HTML com a propriedade `.innerHTML`.
