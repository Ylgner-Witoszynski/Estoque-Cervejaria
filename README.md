## 🍺 Digital Innovation One — Beer Stock API

### Expert Class — Desenvolvimento de testes unitários para validação de uma API REST de gerenciamento de estoques de cerveja

Este projeto foi desenvolvido a partir de uma **Expert Class da Digital Innovation One (DIO)**, com foco no **desenvolvimento de testes unitários** para validar uma **API REST de gerenciamento de estoque de cervejas**, utilizando boas práticas de mercado.

Durante a live coding, são abordados conceitos fundamentais sobre **testes de software**, além da aplicação prática de **TDD (Test Driven Development)** para evolução das funcionalidades da API.

---

## 🎯 Objetivo do Projeto

Além do conteúdo apresentado na Expert Class, este projeto **foi evoluído com melhorias e alterações próprias**, sendo utilizado como parte dos meus **estudos em Qualidade de Software (QA)**, com foco em testes, validação de regras de negócio e segurança de APIs.

As principais evoluções realizadas foram:

- 🔁 **Implementação e aprimoramento da funcionalidade de decrementação de estoque**, garantindo validações de regras de negócio (o estoque nunca pode assumir valores negativos)
- 🔒 **Melhorias na segurança da aplicação com Spring Security**, preparando a API para cenários reais de autenticação, autorização e proteção de endpoints
- 🧪 Uso do projeto como base prática para **estudos em QA**, explorando testes unitários, validação de fluxos, cenários de erro e confiabilidade da API
- 🧠 Ajustes na organização e legibilidade do código, visando melhor manutenibilidade e testabilidade

O projeto demonstra, na prática, como:

- Construir e validar uma API REST com **Spring Boot**
- Aplicar **testes unitários** como parte fundamental do ciclo de desenvolvimento
- Garantir regras de negócio críticas, como controle de estoque mínimo e máximo
- Evoluir uma aplicação base adicionando **segurança, qualidade e robustez**, alinhadas às boas práticas de QA

---

## 📚 Conteúdos Abordados

Durante o desenvolvimento do projeto, foram explorados os seguintes tópicos:

- 📥 Download de um projeto base via **Git** para implementação dos testes
- 🧠 Introdução conceitual sobre testes de software
  - Pirâmide de testes
  - Importância de cada tipo de teste no ciclo de desenvolvimento

- 🔬 Foco em **testes unitários**
  - Por que são essenciais para qualidade e manutenção do código

- 🧪 Principais frameworks de testes em Java
  - **JUnit 5**
  - **Mockito**
  - **Hamcrest**

- ⚙️ Desenvolvimento de testes unitários para funcionalidades básicas:
  - Criação de cervejas
  - Listagem de cervejas
  - Consulta por nome
  - Exclusão de registros

- 🔁 Aplicação de **TDD** em funcionalidades críticas:
  - Incremento de estoque
  - Decremento de estoque

---

## 🚀 Executando o Projeto

### 🔐 Configure as credenciais locais

Antes de iniciar a aplicação ou executar os testes, defina credenciais locais para a autenticação HTTP Basic. Não reutilize senhas pessoais nem exponha a aplicação na internet com esta configuração de demonstração.

**Windows PowerShell**
```powershell
$env:BEERSTOCK_SECURITY_USERNAME = "local-user"
$env:BEERSTOCK_SECURITY_PASSWORD = "defina-uma-senha-local-forte"
```

**macOS, Linux ou Git Bash**
```bash
export BEERSTOCK_SECURITY_USERNAME="local-user"
export BEERSTOCK_SECURITY_PASSWORD="defina-uma-senha-local-forte"
```

### ▶️ Subir a aplicação

Use o Maven Wrapper incluído no repositório.

**Windows PowerShell**
```powershell
.\mvnw.cmd spring-boot:run
```

**macOS, Linux ou Git Bash**
```bash
./mvnw spring-boot:run
```

A aplicação será iniciada em:

```
http://localhost:8080
```

---

### 🧪 Executar os testes unitários

Use o mesmo terminal em que definiu as variáveis de ambiente acima.

**Windows PowerShell**
```powershell
.\mvnw.cmd clean test
```

**macOS, Linux ou Git Bash**
```bash
./mvnw clean test
```

---

## 🌐 Endpoints Principais

Após subir a aplicação, você pode acessar:

- 📄 **Listagem de cervejas**:

```
http://localhost:8080/api/v1/beers
```

- 📘 **Swagger (documentação interativa da API)**:

```
http://localhost:8080/swagger-ui.html
```

---

## 🔐 Credenciais da demonstração

As credenciais HTTP Basic são lidas das variáveis `BEERSTOCK_SECURITY_USERNAME` e `BEERSTOCK_SECURITY_PASSWORD`. Elas são obrigatórias para iniciar a aplicação e não devem ser salvas no repositório.

---

## 🛠️ Tecnologias Utilizadas

- ☕ **Java 17**
- 🌱 **Spring Boot**
- 🗄️ **Spring Data JPA**
- 🧪 **JUnit 5**
- 🎭 **Mockito**
- ✅ **Hamcrest**
- 💾 **H2 Database (em memória)**
- 📘 **Swagger / Springfox**
- 📦 **Maven**

---

## ✅ Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- JDK 17
- Acesso à internet na primeira execução (o Maven Wrapper baixa a versão necessária)
- IntelliJ IDEA Community Edition (ou IDE de sua preferência)
- Git instalado

---

## 🔗 Links Úteis

- 🔧 [SDKMan — Gerenciamento de Java e Maven](https://sdkman.io/)
- 💻 [Download IntelliJ IDEA Community](https://www.jetbrains.com/idea/download)
- ⌨️ [Atalhos do IntelliJ IDEA](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf)
- 🌱 [Site oficial do Spring](https://spring.io/)
- 🧪 [JUnit 5 — Documentação oficial](https://junit.org/junit5/docs/current/user-guide/)
- 🎭 [Mockito — Site oficial](https://site.mockito.org/)
- ✅ [Hamcrest — Site oficial](http://hamcrest.org/JavaHamcrest/)
- 📖 [Testes com Spring Boot — Baeldung](https://www.baeldung.com/spring-boot-testing)
- 🌐 [Padrão arquitetural REST](https://restfulapi.net/)
- 🔺 [Pirâmide de testes — Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html)

---

## 📑 Material de Apoio

- 📊 [Slides utilizados na Expert Class](https://drive.google.com/file/d/1KPh19mvyKirorOI-UsEYHKkmZpet3Ks6/view?usp=sharing)

---

## 👨‍💻 Autor

Projeto desenvolvido durante a **Expert Class da Digital Innovation One**, ministrada por **Rodrigo Peleias**, com adaptações e execução prática para fins educacionais e de portfólio.

---

🚀 _Projeto ideal para demonstrar conhecimentos em backend Java, testes unitários e boas práticas de desenvolvimento._

# Estoque-Cervejaria
