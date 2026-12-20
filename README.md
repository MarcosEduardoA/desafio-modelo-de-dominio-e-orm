# Desafio: Modelo de Domínio e ORM — Sistema EVENTO

Implementação do modelo conceitual e mapeamento objeto-relacional (ORM) do **Sistema EVENTO**, desenvolvido em **Java** com **Spring Boot**, **Spring Data JPA**, **H2 Database** e **Maven**, incluindo o *seeding* inicial da base de dados conforme a especificação e o diagrama de objetos.

## Sobre o Projeto

O sistema modela o gerenciamento de participantes e atividades de um evento acadêmico (tais como cursos, oficinas, palestras e atividades práticas), contemplando:

- **Participante:** cadastro com `id` (`Integer`), `nome` (`String`) e `email` (`String`).
- **Atividade:** cadastro com `id` (`Integer`), `nome` (`String`), `descricao` (`String`) e `preco` (`Double`).
- **Categoria:** classificação das atividades com `id` (`Integer`) e `descricao` (`String`).
- **Bloco:** intervalos de ocorrência de cada atividade com `id` (`Integer`), `inicio` (`Instant`) e `fim` (`Instant`).

### Relacionamentos do Modelo de Domínio

- **Atividade ↔ Categoria (`N:1`):** cada atividade pertence a uma categoria (`categoria`), e uma categoria pode agrupar várias atividades (`atividades`).
- **Atividade ↔ Bloco (`1:N`):** uma atividade pode ser dividida em um ou mais blocos de horário (`blocos`), e cada bloco pertence a uma única atividade (`atividade`).
- **Participante ↔ Atividade (`N:N`):** um participante pode se inscrever em várias atividades (`atividades`), e uma atividade pode ter vários participantes (`participantes`).

## Tecnologias Utilizadas

- **Java**
- **Spring Boot** (`Spring Web`, `Spring Data JPA`)
- **H2 Database** (banco de dados relacional em memória / arquivo com H2 Console)
- **Maven** (gerenciamento de dependências e *build*)

## Carga Inicial (*Seeding*)

A aplicação realiza automaticamente o *seeding* das entidades e de seus respectivos relacionamentos na inicialização, reproduzindo o diagrama de objetos especificado:

- **Categorias:** `Curso` (`id = 1`) e `Oficina` (`id = 2`).
- **Atividades:**
  - `Curso de HTML` (`id = 1`, `preco = 80.00`, categoria `Curso`)
  - `Oficina de Github` (`id = 2`, `preco = 50.00`, categoria `Oficina`)
- **Blocos de horário:**
  - `id = 1`: `25/09/2017 08:00:00` às `25/09/2017 11:00:00` (vinculado ao `Curso de HTML`)
  - `id = 2`: `25/09/2017 14:00:00` às `25/09/2017 18:00:00` (vinculado à `Oficina de Github`)
  - `id = 3`: `26/09/2017 08:00:00` às `26/09/2017 11:00:00` (vinculado à `Oficina de Github`)
- **Participantes e inscrições:**
  - `José Silva` (`jose@gmail.com`) — inscrito no `Curso de HTML` e na `Oficina de Github`
  - `Tiago Faria` (`tiago@gmail.com`) — inscrito no `Curso de HTML`
  - `Maria do Rosário` (`maria@gmail.com`) — inscrito no `Curso de HTML` e na `Oficina de Github`
  - `Teresa Silva` (`teresa@gmail.com`) — inscrito na `Oficina de Github`

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   ```
2. Acesse a pasta raiz do projeto:
   ```bash
   cd <NOME_DA_PASTA_DO_PROJETO>
   ```
3. Execute a aplicação utilizando o Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(No Windows, utilize `mvnw.cmd spring-boot:run`.)*

## Acessando o H2 Console

Com a aplicação em execução:

1. Acesse no navegador a URL configurada para o H2 Console (padrão: `http://localhost:8080/h2-console`).
2. Informe a **JDBC URL** configurada em `src/main/resources/application.properties` (por exemplo, `jdbc:h2:mem:testdb`), o usuário e a senha correspondentes.
3. Conecte-se para inspecionar as tabelas geradas, chaves estrangeiras/tabelas associativas e os registros inseridos pelo *seeding*.
