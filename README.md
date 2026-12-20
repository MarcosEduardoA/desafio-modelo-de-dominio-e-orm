# Desafio: Modelo de Domínio e ORM — Sistema EVENTO

Implementação do modelo conceitual e mapeamento objeto-relacional (ORM) do **Sistema de Administração de eventos acadêmicos**, desenvolvido em **Java** com **Spring Boot**, **Spring Data JPA**, **H2 Database** e **Maven**, incluindo o *seeding* inicial da base de dados conforme a especificação e o diagrama de objetos.

## Sobre o Projeto

O sistema modela o gerenciamento de participantes e atividades de um evento acadêmico (tais como cursos, oficinas, palestras e atividades práticas), contemplando:

<img width="1255" height="480" alt="entidade-relacionamentos-desafio-2" src="https://github.com/user-attachments/assets/01c63643-22d1-4483-8894-af5187fd87dd" />

## Tecnologias Utilizadas

- **Java**
- **Spring Boot** (`Spring Web`, `Spring Data JPA`)
- **H2 Database** (banco de dados relacional em memória / arquivo com H2 Console)
- **Maven** (gerenciamento de dependências e *build*)

## Carga Inicial (*Seeding*)

A aplicação realiza automaticamente o *seeding* das entidades e de seus respectivos relacionamentos na inicialização, reproduzindo o diagrama de objetos especificado:

<img width="1192" height="699" alt="seeding-desafio2" src="https://github.com/user-attachments/assets/06feed52-5801-4957-a182-77dba9ec548a" />

## Como Executar o Projeto

1. Baixe ou clone o projeto para a sua máquina.

2. Abra a pasta do projeto em sua IDE Java (ex.: Spring Tool Suite ou IntelliJ IDEA).

3. Execute a classe principal da aplicação.

4. Acesse no navegador a URL configurada para o H2 Console (padrão: `http://localhost:8080/h2-console`).

5. Informe a **JDBC URL** configurada em `src/main/resources/application.properties` (por exemplo, `jdbc:h2:mem:testdb`), o usuário e a senha correspondentes.

6. Conecte-se para inspecionar as tabelas geradas, chaves estrangeiras/tabelas associativas e os registros inseridos pelo *seeding*.
