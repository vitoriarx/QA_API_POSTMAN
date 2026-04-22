# Teste de API com o Postman

## Sobre o projeto

Este projeto demonstra a execução de testes de API utilizando o Postman, com foco em validação funcional, testes negativos e automação básica.

---

## Tecnologias utilizadas

* Postman
* API ReqRes

---

## Cenários testados

### Testes positivos

* Listagem de usuários
* Criação de usuário

### Testes negativos

* Usuário não encontrado
* Criação com dados inválidos

---

## Evidências de testes

### GET - List Users (Sucesso)

Valida:

* Status 200
* Estrutura da resposta
* Lista de usuários retornada

![List Users](evidence/list_user.png)
---

### POST - Create User (Sucesso)

Valida:

* Status 201
* Retorno de ID
* Data válida

![Create Users](evidence/create_user.png).

---

### GET - User Not Found (Erro)

Valida:

* Status 404
* Recurso inexistente

![User Not Found](evidence/user_not_found.png)

---

### POST - Create User (Cenário Negativo)

Valida:

* Tratamento de erro
* Resposta inesperada da API

![Create User Negative](evidence/create_user_negative.png)

---

## Como executar

1. Importar collection no Postman
2. Importar environment
3. Configurar variável `api_key`
4. Executar os testes

---

## Observação

A API utilizada é mock, portanto os dados não são persistidos.

---

