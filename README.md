# Ruumy E2E

Suíte de testes end-to-end da API **Ruumy**, um sistema para gerenciar salas de reunião em escritórios e coworkings. A aplicação permite consultar salas disponíveis, reservar horários e cancelar reservas, respeitando as regras de negócio do agendamento.

Este projeto foi desenvolvido no contexto do curso da **Build & Run**, com foco na automação de testes E2E utilizando **BDD (Behavior-Driven Development)** e **Cucumber**.

![Visão geral do Ruumy](docs/images/ruumy-overview.png)

## Regras de negócio testadas

- Uma sala pode ser reservada em um horário disponível.
- Dois agendamentos não podem ocupar a mesma sala no mesmo horário.
- Uma reserva pode ser cancelada antes do seu horário de início.
- Uma reserva passada ou já iniciada não pode ser cancelada.
- As salas cadastradas devem estar disponíveis para consulta.

## Cenários E2E

Os comportamentos esperados são escritos em Gherkin, na forma `Given / When / Then`, e organizados por funcionalidade:

| Feature | Cobertura |
| --- | --- |
| `room.feature` | Listagem das salas cadastradas |
| `book.feature` | Reserva de sala disponível e conflito de horário |
| `unbook.feature` | Cancelamento válido e tentativa de cancelamento após o início |
| `site.feature` | Exemplo introdutório de verificação de disponibilidade de um site |

Exemplo de cenário de cancelamento:

```gherkin
Scenario: Unbook a booked room
  Given the room "Sala América do Norte" exists
  And the room has no bookings for today
  And I book the room for one hour from now
  And I get the book number
  When I try to unbook the room
  Then the room should be successfully unbooked
```

## Tecnologias

- Java 25
- Spring Boot 4.1
- Maven Wrapper
- Cucumber 7
- JUnit Platform
- REST Assured

## Como os testes funcionam

As features descrevem o comportamento do sistema em linguagem de negócio. As step definitions transformam cada passo em chamadas HTTP feitas com REST Assured contra a API Ruumy.

O `ScenarioContext` compartilha dados somente durante o cenário atual, como o identificador da sala, o número da reserva e a última resposta HTTP. O Spring integra e instancia os componentes usados pelos passos, enquanto o JUnit Platform executa a suíte Cucumber.

Durante os testes, são exercitados os seguintes endpoints da API:

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| `GET` | `/rooms` | Consultar salas |
| `POST` | `/bookings` | Criar uma reserva |
| `DELETE` | `/bookings/{bookNumber}` | Cancelar uma reserva |
| `DELETE` | `/test-utils/bookings?room_id={id}` | Limpar reservas da sala antes do cenário |

## Pré-requisitos

Antes de executar a suíte, é necessário ter:

- Java 25 instalado e configurado;
- a API Ruumy em execução;
- as salas usadas nos cenários cadastradas no backend.

Por padrão, os testes acessam a API em:

```properties
backend.url=http://localhost:8080
```

O endereço pode ser alterado em [`src/test/resources/application.properties`](src/test/resources/application.properties).

## Executando os testes

Com a API Ruumy em execução, use o Maven Wrapper incluído no projeto.

No Windows:

```powershell
.\mvnw.cmd test
```

No Linux ou macOS:

```bash
./mvnw test
```

Para executar somente a suíte Cucumber:

```powershell
.\mvnw.cmd -Dtest=RuumyE2ETest test
```

As requisições e respostas HTTP são exibidas no terminal durante a execução para facilitar a análise de falhas.

## Relatório do Cucumber

Ao final da execução, o Cucumber gera um relatório HTML em:

```text
target/cucumber-report.html
```

Abra esse arquivo no navegador para consultar os cenários, passos e resultados da execução.

## Estrutura do projeto

```text
src
└── test
    ├── java/tech/buildrun/ruumye2e
    │   ├── config/             # Configuração HTTP e contexto dos cenários
    │   ├── dto/                # Objetos usados nas requisições e respostas
    │   ├── service/            # Operações reutilizáveis da API
    │   ├── stepdefinitions/    # Implementação dos passos Given/When/Then
    │   └── RuumyE2ETest.java   # Runner da suíte Cucumber
    └── resources
        ├── features/           # Cenários BDD escritos em Gherkin
        └── application.properties
```

## Objetivo educacional

Além de validar o Ruumy de ponta a ponta, este repositório demonstra como:

- transformar regras de negócio em cenários executáveis;
- escrever testes legíveis para pessoas técnicas e de negócio;
- integrar Cucumber, Spring e JUnit Platform;
- testar APIs REST com REST Assured;
- compartilhar o contexto entre passos sem acoplar os cenários;
- gerar evidências da execução em um relatório HTML.

---

Projeto desenvolvido durante o curso de testes e QA da **Build & Run**.
