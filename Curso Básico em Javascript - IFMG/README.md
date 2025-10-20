# Aula JS - Consulta de CEP via API

Este é um projeto simples para demonstrar como fazer uma consulta a uma API externa usando JavaScript puro.

## 📜 Descrição

O script solicita ao usuário que digite um CEP (Código de Endereçamento Postal) através de um `prompt`. Em seguida, ele utiliza a `fetch` API do JavaScript para fazer uma requisição à [BrasilAPI](https://brasilapi.com.br/) com o CEP informado.

Após receber a resposta, o script exibe o endereço completo (rua, bairro, cidade e estado) diretamente na página HTML.

## 🚀 Conceitos Abordados

- Manipulação do DOM (`document.body.innerHTML`).
- Requisições HTTP com a `fetch` API.
- Uso de Promises (`.then()`).
- Tratamento de erros em Promises (`.catch()`).
- Conversão de respostas para o formato JSON (`response.json()`).
