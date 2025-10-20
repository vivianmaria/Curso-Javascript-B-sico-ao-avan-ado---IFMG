# Projeto Final - Formulário Dinâmico com JavaScript (Curso IFMG)

Este repositório contém o projeto de conclusão do curso de JavaScript, que une diversas funcionalidades em uma única aplicação: um formulário de cadastro inteligente.

## 📜 Descrição

Este projeto é uma página web que apresenta um formulário de cadastro com três funcionalidades principais implementadas com JavaScript puro, demonstrando a manipulação do DOM, o consumo de APIs externas e a manipulação de arquivos locais no navegador.

## ✨ Funcionalidades

O formulário é capaz de executar as seguintes ações:

1.  **Busca de Endereço via CEP:**

    - Ao digitar um CEP válido e sair do campo, o sistema automaticamente faz uma requisição para a [BrasilAPI](https://brasilapi.com.br/).
    - Os campos de Rua, Bairro, Cidade e Estado são preenchidos com os dados retornados pela API e desabilitados para edição.

2.  **Salvar Dados em Arquivo (`.json`):**

    - O botão "Salvar" coleta todas as informações preenchidas no formulário.
    - Os dados são convertidos para o formato JSON e um arquivo `dados.json` é gerado e baixado no computador do usuário.

3.  **Carregar Dados de Arquivo (`.json`):**
    - Através do botão "Escolher arquivo", o usuário pode selecionar um arquivo `.json` (como o que foi salvo anteriormente).
    - O script lê o arquivo e preenche automaticamente todos os campos do formulário com as informações contidas nele.

## 🚀 Tecnologias e Conceitos Abordados

- **Manipulação do DOM:** Seleção de elementos (`getElementById`), leitura e alteração de valores (`.value`), e manipulação de atributos (`disabled`).
- **Eventos:** Utilização de `onfocusout`, `onchange` e `onclick` para disparar funções a partir da interação do usuário.
- **JavaScript Assíncrono:** Uso da `fetch` API para fazer requisições HTTP e gerenciamento de respostas com Promises (`.then()` e `.catch()`).
- **Consumo de APIs:** Integração com um serviço externo (BrasilAPI) para obter dados.
- **Manipulação de JSON:** Conversão de objetos para texto com `JSON.stringify()` e de texto para objetos com `JSON.parse()`.
- **Manipulação de Arquivos (Client-Side):**
  - Leitura de arquivos locais com a `FileReader` API.
  - Criação e download de arquivos no navegador com `Blob`, `URL.createObjectURL` e simulação de cliques em links (`<a>`).

## 💿 Como Usar

1.  Salve o arquivo `JS Assíncrono.html` em seu computador.
2.  Abra-o em qualquer navegador de internet moderno.
3.  **Para testar a busca de CEP:** Digite um CEP válido no campo correspondente (ex: "01001000") e clique fora do campo. Os campos de endereço serão preenchidos.
4.  **Para testar o salvamento:** Preencha o campo "Nome" e clique no botão "Salvar". O arquivo `dados.json` será baixado.
5.  **Para testar o carregamento:** Atualize a página, clique em "Escolher arquivo" e selecione o `dados.json` que você acabou de salvar. O formulário será preenchido com os seus dados.
