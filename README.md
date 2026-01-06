# Adopet API - Estudo de Exceções em Java

Este projeto é uma API Rest para a aplicação Adopet, desenvolvida com o objetivo principal de estudar o tratamento de exceções em Java e Spring Boot. O projeto abrange desde conceitos básicos da linguagem até implementações avançadas de tratamento global em uma aplicação web.
Projeto feito em guia com curso da Alura.

## 📚 Tópicos Cobertos

O projeto explora os seguintes conceitos fundamentais:

* **Pilha de execução (Call Stack):** Entendimento de como os métodos são empilhados durante a execução e como uma exceção percorre a pilha até ser tratada ou encerrar o programa.
* **Conceito de Exceções (Exceptions):** Erros ou situações inesperadas em tempo de execução que interrompem o fluxo normal da aplicação.
* **Tratamento com try-catch:** Uso de blocos `try` para código passível de falha e `catch` para captura e tratamento, incluindo múltiplos blocos `catch`.
* **Multi-catch e Operador Pipe (|):** Captura de múltiplas exceções em um único bloco para redução de duplicidade de código.
* **Exceções Customizadas:** Implementação de classes próprias (ex: `AdocaoException`) para representar regras de negócio específicas.
* **Lançamento de Exceções (throw):** Uso da palavra-chave `throw` para sinalizar falhas, como no processo de solicitação de adoção.
* **Tipos de Exceções:**
    * **Checked exceptions:** Verificadas pelo compilador, obrigando o tratamento ou declaração (`throws`).
    * **Unchecked exceptions:** (RuntimeException) Não verificadas pelo compilador, geralmente indicando erros de lógica ou violação de regras de negócio.
* **Propagação de Exceções:** Repasse de exceções pela pilha para separação de responsabilidades.
* **Tratamento Global no Spring:** Uso de `@RestControllerAdvice` e `@ExceptionHandler` para centralizar e padronizar as respostas de erro da API.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Java 17
* **Framework:** Spring Boot 3.2.2
* **Gerenciador de Dependências:** Maven
* **Banco de Dados:** MySQL
* **Migrações:** Flyway
* **Outras:** Lombok, Spring Data JPA, Bean Validation

## 🚀 Como Começar

### Pré-requisitos

* JDK 17 ou superior
* Maven 3.6+
* MySQL 8.0+

### Configuração do Banco de Dados

1. Crie um banco de dados no MySQL chamado `curso`.
2. Verifique ou altere as credenciais no arquivo `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost/curso
   spring.datasource.username=seu_usuario
   spring.datasource.password=sua_senha
   ```

### Instalação e Execução

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/java-exceptions-projeto_inicial.git
   ```
2. Navegue até o diretório do projeto:
   ```bash
   cd java-exceptions-projeto_inicial
   ```
3. Compile o projeto:
   ```bash
   ./mvnw clean install
   ```
4. Execute a aplicação:
   ```bash
   ./mvnw spring-boot:run
   ```

A API estará disponível em `http://localhost:8080`.

## 📖 Scripts e Pontos de Entrada

* **ApiApplication.java:** Ponto de entrada principal da aplicação Spring Boot.
* **PilhaDeExecucao.java:** Classe simples (fora do contexto Spring) utilizada para exercícios práticos de visualização da *Call Stack* e comportamento de exceções.
* **./mvnw:** Wrapper do Maven para execução de comandos de build e testes sem necessidade de instalação global.

## ⚙️ Variáveis de Ambiente

Atualmente o projeto utiliza as configurações padrão no `application.properties`.

## 📁 Estrutura do Projeto

```text
src/main/java
├── PilhaDeExecucao.java           # Exemplo didático de Call Stack
└── adopet/api
    ├── ApiApplication.java        # Main class
    ├── controller                 # Endpoints da API
    ├── dto                        # Objetos de Transferência de Dados
    ├── exception                  # Tratamento de erros e exceções customizadas
    ├── model                      # Entidades de domínio
    ├── repository                 # Interfaces de acesso ao banco
    └── service                    # Lógica de negócio e lançamento de exceções
```

## 📄 Licença

Este projeto é para fins educacionais.
