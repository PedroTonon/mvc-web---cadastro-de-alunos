# MVC Web - Cadastro de Alunos

## Sobre o Projeto

Projeto desenvolvido como atividade acadêmica da disciplina de Arquitetura de Software com o objetivo de aplicar o padrão arquitetural MVC (Model-View-Controller) em uma aplicação Web utilizando Spring Boot e Thymeleaf.

A aplicação permite o cadastro simples de alunos por meio de um formulário e a exibição dos dados cadastrados em uma lista.

## Arquitetura MVC

### Model

**Aluno.java**

Responsável por representar a entidade Aluno e suas regras de negócio básicas, como a validação do nome.

### Controller

**AlunoController.java**

Responsável por receber as requisições HTTP, processar os dados enviados pelo formulário e encaminhar as informações para as views.

### View

**alunos-form.html**

Tela responsável pela entrada dos dados do aluno.

**alunos-lista.html**

Tela responsável pela exibição dos alunos cadastrados.

## Tecnologias Utilizadas

* Java
* Spring Boot
* Thymeleaf
* Maven
* Git
* GitHub

## Estrutura do Projeto

```text
src
└─ main
   ├─ java
   │  └─ com.exemplo.mvc
   │      ├─ controller
   │      │   └─ AlunoController.java
   │      ├─ model
   │      │   └─ Aluno.java
   │      └─ MvcApplication.java
   │
   └─ resources
      ├─ templates
      │   ├─ alunos-form.html
      │   └─ alunos-lista.html
      └─ application.properties
```

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/PedroTonon/mvc-web---cadastro-de-alunos
```

2. Abra o projeto no VS Code.

3. Execute a classe `MvcApplication`.

4. Acesse no navegador:

```text
http://localhost:8080/alunos
```

## Objetivos da Atividade

* Aplicar o padrão MVC em uma aplicação Web.
* Compreender a separação entre Model, View e Controller.
* Utilizar Spring Boot para desenvolvimento Web.
* Praticar versionamento de código utilizando Git e GitHub.
* Consolidar conceitos de Arquitetura de Software por meio de uma aplicação funcional.

## Autor

Pedro Paulo
