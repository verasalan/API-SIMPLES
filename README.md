# API Simples de Gerenciamento de Tarefas

Uma API REST minimalista construída com **Java** e **Spring Boot** para gerenciar uma lista de tarefas. Este projeto serve como um exemplo básico de como criar endpoints para operações de criação e leitura de dados.

## Funcionalidades

A API permite realizar as seguintes ações:

* **Listar todas as tarefas:** Visualizar todas as tarefas atualmente cadastradas.
* **Adicionar uma nova tarefa:** Incluir uma nova tarefa na lista.
* **Limpar todas as tarefas:** Remover todas as tarefas existentes.

## Tecnologias Utilizadas

* **Java 17+**
* **Spring Boot:** Framework principal para a criação da API.
* **Maven:** Gerenciador de dependências e build do projeto.
* **Spring Web:** Para a criação de endpoints REST.

## Como Executar o Projeto

**Pré-requisitos:**
* Java JDK (versão 17 ou superior)
* Apache Maven

**Passos:**
1.  Clone este repositório:
    ```bash
    git clone https://github.com/verasalan/API-SIMPLES.git
    cd API-SIMPLES
    ```
2.  Execute a aplicação usando o Maven:
    ```bash
    mvn spring-boot:run
    ```
3.  O servidor iniciará e estará disponível em `http://localhost:8080`.

## Endpoints da API

A API expõe os seguintes endpoints, que podem ser testados com ferramentas como Postman, Insomnia ou clientes de linha de comando.

| Verbo HTTP | Endpoint | Descrição | Corpo da Requisição (Exemplo) |
| :--- | :--- | :--- | :--- |
| `GET` | `/tarefas` | Retorna a lista de todas as tarefas. | N/A |
| `POST` | `/tarefas` | Adiciona uma nova tarefa à lista. | `{ "descricao": "Estudar Spring Boot" }` |
| `DELETE` | `/tarefas` | Limpa a lista, removendo todas as tarefas.| N/A |

---

### Exemplo de Uso com HTTPie

O [HTTPie](https://httpie.io/) é uma alternativa moderna e amigável ao `curl` para testes de API via linha de comando.

**Listar Tarefas:**
```bash
http GET http://localhost:8080/tarefas
```

**Adicionar uma Nova Tarefa:**
*(O HTTPie formata o JSON e os cabeçalhos para você automaticamente)*
```bash
http POST http://localhost:8080/tarefas descricao="Fazer o deploy da API"
```

**Limpar Todas as Tarefas:**
```bash
http DELETE http://localhost:8080/tarefas
```