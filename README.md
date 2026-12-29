<div align="center">

<p><sub>IBTRIZ.EXE / PROJECT 001 · MOTORSPORT SYSTEMS</sub></p>

# STINTLAB

### Race Strategy Simulator

*From race data to strategic decisions.*

<img src="https://readme-typing-svg.herokuapp.com?font=Share+Tech+Mono&pause=1400&color=74A8FD&center=true&vCenter=true&width=520&lines=ANALYZE.+SIMULATE.+COMPARE.;ENGINEERING+THE+PIT+WALL.;DATA+IN.+STRATEGY+OUT." alt="StintLab — Analyze, simulate, compare" />

<p>
  <img src="https://img.shields.io/badge/STATUS-PLANNING-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Status: Planning" />
  <img src="https://img.shields.io/badge/FOCUS-BACKEND-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Focus: Backend" />
  <img src="https://img.shields.io/badge/LANGUAGE-JAVA-74A8FD?style=flat-square&labelColor=0A0A0F&logo=openjdk&logoColor=74A8FD" alt="Java" />
  <img src="https://img.shields.io/badge/DOMAIN-MOTORSPORT-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Motorsport" />
</p>

<p><b>Backend engineering · Race strategy · Data integration</b></p>

[English](#english) · [Português](#português) · [Architecture](#architecture)

</div>

---

<a id="english"></a>

# 🇬🇧 English

```text
// SYSTEM BOOT: STINTLAB.exe

PROJECT     : 001 — RACE STRATEGY SIMULATOR
CORE        : BACKEND ENGINEERING
LANGUAGE    : JAVA
DOMAIN      : MOTORSPORT ANALYTICS
EXTENSIONS  : DATA ENGINEERING / CLOUD

OBJECTIVE   : Turn race data into strategic insights.
```

## 01 / Overview

**StintLab** is a personal engineering project focused on motorsport race strategy analysis.

The goal is to build a Java backend that imports public racing data, models race conditions, and allows users to configure, simulate, and compare different race strategies.

The project combines backend engineering, domain modeling, data integration, and software quality practices through a practical motorsport use case.

The initial implementation focuses on a simplified, deterministic simulation model. Its assumptions and limitations will be explicit, making the results explainable, reproducible, and testable.

### Core capabilities

- Import historical race data from public APIs.
- Normalize and persist racing information.
- Explore sessions, drivers, laps, stints, and pit stops.
- Configure custom tyre and pit stop strategies.
- Estimate total race time using configurable parameters.
- Compare multiple strategic scenarios through a REST API.

> This project is an educational simulation, not a professional race engineering tool. Its estimates should not be interpreted as predictions of real-world racing performance.

## 02 / Project Goals

The project aims to demonstrate practical knowledge of:

| Domain | Engineering focus |
|---|---|
| Backend | Java, Spring Boot, REST APIs |
| Software Design | Domain modeling, modular architecture, business rules |
| Databases | PostgreSQL, relational modeling, migrations |
| Quality | Unit testing, integration testing, validation |
| Integration | External APIs, data normalization, error handling |
| DevOps | Docker, CI/CD, automated deployment |
| Cloud | AWS infrastructure and observability |
| Data Engineering | Data ingestion, transformation, data quality, and analytics |

The backend is the primary product. Data engineering and frontend capabilities are planned as optional extensions after the core application is functional.

## 03 / Scope

### Core MVP

The first version focuses on one complete workflow:

1. Import a historical race session.
2. Normalize and persist the available data.
3. Retrieve race information through a REST API.
4. Configure a manual race strategy.
5. Execute a simplified simulation.
6. Compare at least two strategic scenarios.

Results will initially be exposed as structured JSON through the API and Swagger UI.

### Simulation model

The initial engine will use a simplified mathematical model.

```text
lap_time =
    base_lap_time
    + tyre_degradation_penalty
    + fuel_penalty

total_race_time =
    sum(lap_times)
    + pit_loss * pit_stops
```

The model will consider:

- Base lap time from historical data or configurable values.
- Tyre compound and tyre age.
- Configurable degradation penalties.
- Simplified fuel effects, if supported by available parameters.
- Pit stop timing and estimated pit lane loss.

All modeled values will be configurable and documented.

**The first version will prioritize explainability and testability over physical realism.**

### Out of scope for the initial version

- Live timing and real-time race monitoring.
- Professional-grade race performance predictions.
- Dynamic traffic and overtaking simulation.
- Safety car and changing weather scenarios.
- Machine learning-based predictions.
- Microservices and Kubernetes.
- Authentication and multi-user support.
- Complex frontend applications.

These features may be considered in future iterations, but they are not requirements for the MVP.

## 04 / Data Sources

The project will rely on publicly available motorsport data.

| Source | Purpose | Status |
|---|---|---|
| [OpenF1](https://openf1.org/docs/) | Historical sessions, laps, stints, pit stops, telemetry and weather | Candidate primary source |
| [Jolpica-F1](https://github.com/jolpica/jolpica-f1) | Historical results, seasons, drivers and circuits | Complementary source |
| [FastF1](https://docs.fastf1.dev/) | Specialized motorsport data exploration and offline analysis | Optional Python extension |

**Data availability is not guaranteed across every session or endpoint.** The first development milestone will validate coverage, fields, limitations, and applicable usage terms before selecting a pilot race.

### Data classification

The application will distinguish between two types of information:

**Imported data**

- Race sessions and circuits.
- Drivers and results.
- Lap and sector times.
- Tyre stints and compounds.
- Pit stops.
- Weather and telemetry, when available.

**Modeled data**

- Tyre degradation assumptions.
- Simplified fuel effects.
- Estimated pit lane loss.
- Strategic scenario calculations.

Imported information and modeled estimates must remain distinguishable throughout the application.

## 05 / Architecture

The initial architecture will follow a modular monolith approach.

```mermaid
flowchart TD
    A[Public Motorsport APIs] --> B[Data Integration]
    B --> C[Normalization]
    C --> D[(PostgreSQL)]

    E[REST API] --> F[Application Layer]
    F --> D
    F --> G[Strategy Engine]
    G --> H[Simulation Results]
    H --> E
```

### Planned domain modules

| Module | Responsibility |
|---|---|
| `race` | Race and event information |
| `session` | Practice, qualifying, and race sessions |
| `driver` | Driver information |
| `lap` | Lap and sector data |
| `strategy` | Manual strategy configuration |
| `simulation` | Strategy calculations and comparisons |
| `integration` | External data source adapters |
| `shared` | Shared technical components |

The structure may evolve as domain complexity grows.

The goal is to keep business rules independent from external integrations and persistence details.

## 06 / Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-0A0A0F?style=flat-square&logo=openjdk&logoColor=74A8FD)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0A0A0F?style=flat-square&logo=springboot&logoColor=74A8FD)
![Maven](https://img.shields.io/badge/Maven-0A0A0F?style=flat-square&logo=apachemaven&logoColor=74A8FD)

**Database & API**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![Flyway](https://img.shields.io/badge/Flyway-0A0A0F?style=flat-square&logoColor=74A8FD)
![OpenAPI](https://img.shields.io/badge/OpenAPI-0A0A0F?style=flat-square&logo=openapiinitiative&logoColor=74A8FD)

**Quality & DevOps**

![JUnit](https://img.shields.io/badge/JUnit_5-0A0A0F?style=flat-square&logo=junit5&logoColor=74A8FD)
![Mockito](https://img.shields.io/badge/Mockito-0A0A0F?style=flat-square&logoColor=74A8FD)
![Docker](https://img.shields.io/badge/Docker-0A0A0F?style=flat-square&logo=docker&logoColor=74A8FD)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0A0A0F?style=flat-square&logo=githubactions&logoColor=74A8FD)

**Cloud & Observability**

![AWS](https://img.shields.io/badge/AWS-0A0A0F?style=flat-square&logo=amazonaws&logoColor=74A8FD)
![Terraform](https://img.shields.io/badge/Terraform-0A0A0F?style=flat-square&logo=terraform&logoColor=74A8FD)
![Datadog](https://img.shields.io/badge/Datadog-0A0A0F?style=flat-square&logo=datadog&logoColor=74A8FD)

*The stack above represents the planned technology choices. Dependencies and versions will be finalized during implementation.*

## 07 / Roadmap

The project will evolve incrementally, prioritizing the backend before optional extensions.

| Milestone | Description | Priority |
|---|---|---|
| M0 | Data discovery and source validation | Core |
| M1 | Backend foundation and database setup | Core |
| M2 | External data ingestion and persistence | Core |
| M3 | Domain modeling and strategy engine | Core |
| M4 | REST API and MVP | Core |
| M5 | Frontend and BFF | Optional |
| M6 | Quality, CI/CD, cloud deployment and observability | Core |
| M7 | Python, data contracts and local data pipeline | Optional |
| M8 | AWS Data Platform and DataOps | Optional |
| M9 | Advanced simulations and distributed processing | Optional |

**Scope rule:** Optional milestones will only begin after the core application is implemented, tested, deployed, and documented.

### Future data engineering extension

The project may evolve into a small analytical data platform:

```text
Backend API / Public Data
          |
          v
      S3 Bronze
          |
          v
    Glue Data Catalog
          |
          v
      Glue Jobs
          |
          v
       S3 Silver
          |
          v
        Athena
          |
          v
   Analytical Insights
```

Potential technologies:

- Python and pandas.
- Parquet and data contracts.
- Amazon S3.
- AWS Glue.
- Amazon Athena.
- IAM and AWS security services.
- Terraform and GitHub Actions.
- CloudWatch and Datadog.

This extension will focus on data quality, reproducibility, idempotency, governance, observability, and cost awareness.

## 08 / Engineering Principles

- **Simplicity first:** Avoid unnecessary infrastructure and premature abstraction.
- **Domain-driven thinking:** Model business concepts before implementing technical layers.
- **Testability:** Business rules must be independently testable.
- **Data integrity:** Validate external data before persisting or processing it.
- **Reproducibility:** The same simulation inputs and model version should produce the same results.
- **Observability:** Make application behavior and failures visible.
- **Explicit assumptions:** Distinguish imported facts from estimated values.
- **Incremental evolution:** Introduce complexity only when a real requirement justifies it.

## 09 / Development

The project is currently in the planning and discovery stage.

Implementation instructions will be added as the initial application structure, database configuration, and development environment become available.

### Planned local environment

- Java LTS.
- Maven.
- PostgreSQL.
- Docker.
- Git.

### Initial setup checklist

- [ ] Validate the first data source.
- [ ] Select a historical pilot race.
- [ ] Document API endpoints and data contracts.
- [ ] Define imported versus modeled information.
- [ ] Create the Spring Boot application.
- [ ] Configure PostgreSQL and Flyway.
- [ ] Implement the first vertical slice.
- [ ] Add automated tests and CI.

## 10 / Project Status

```text
STINTLAB — DEVELOPMENT LOG

[M0] Data discovery             PENDING
[M1] Backend foundation         PENDING
[M2] Data ingestion             PENDING
[M3] Strategy engine            PENDING
[M4] API MVP                    PENDING
[M6] Cloud & operability        PENDING

NEXT ACTION:
Validate data coverage and select the pilot race.
```

**Target:** First backend version — September 2027.

The roadmap is a development guide, not a commitment to deliver every optional feature by that date.

## 11 / References

- [OpenF1 Documentation](https://openf1.org/docs/)
- [OpenF1 GitHub](https://github.com/openf1/openf1)
- [Jolpica-F1 API](https://api.jolpi.ca/ergast/f1/)
- [Jolpica-F1 GitHub](https://github.com/jolpica/jolpica-f1)
- [FastF1 Documentation](https://docs.fastf1.dev/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/index.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

<a id="português"></a>

# 🇧🇷 Português

```text
// SYSTEM BOOT: STINTLAB.exe

PROJETO      : 001 — SIMULADOR DE ESTRATÉGIAS DE CORRIDA
NÚCLEO       : ENGENHARIA BACKEND
LINGUAGEM    : JAVA
DOMÍNIO      : ANÁLISE DE AUTOMOBILISMO
EXTENSÕES    : ENGENHARIA DE DADOS / CLOUD

OBJETIVO     : Transformar dados de corrida em insights estratégicos.
```

## 01 / Visão geral

**StintLab** é um projeto pessoal de engenharia focado na análise de estratégias de corrida no automobilismo.

O objetivo é construir um backend em Java capaz de importar dados públicos de automobilismo, modelar condições de corrida e permitir que usuários configurem, simulem e comparem diferentes estratégias.

O projeto combina engenharia backend, modelagem de domínio, integração de dados e práticas de qualidade de software por meio de um caso de uso prático relacionado ao automobilismo.

A implementação inicial será baseada em um modelo de simulação simplificado e determinístico. Suas premissas e limitações serão explícitas, tornando os resultados explicáveis, reproduzíveis e testáveis.

### Funcionalidades principais

- Importar dados históricos de corridas por meio de APIs públicas.
- Normalizar e persistir informações de automobilismo.
- Consultar sessões, pilotos, voltas, stints e pit stops.
- Configurar estratégias personalizadas de pneus e pit stops.
- Estimar o tempo total de corrida utilizando parâmetros configuráveis.
- Comparar diferentes cenários estratégicos por meio de uma API REST.

> Este projeto é uma simulação educacional, não uma ferramenta profissional de engenharia de corrida. Suas estimativas não devem ser interpretadas como previsões de desempenho em competições reais.

## 02 / Objetivos do projeto

O projeto busca demonstrar conhecimentos práticos em:

| Domínio | Foco em engenharia |
|---|---|
| Backend | Java, Spring Boot, APIs REST |
| Design de Software | Modelagem de domínio, arquitetura modular, regras de negócio |
| Banco de dados | PostgreSQL, modelagem relacional, migrations |
| Qualidade | Testes unitários, testes de integração, validações |
| Integração | APIs externas, normalização de dados, tratamento de erros |
| DevOps | Docker, CI/CD, deploy automatizado |
| Cloud | Infraestrutura AWS e observabilidade |
| Engenharia de Dados | Ingestão, transformação, qualidade e análise de dados |

O backend é o produto principal. As funcionalidades de engenharia de dados e frontend estão planejadas como extensões opcionais, após a aplicação principal estar funcional.

## 03 / Escopo

### MVP principal

A primeira versão terá como foco um fluxo completo:

1. Importar uma sessão histórica de corrida.
2. Normalizar e persistir os dados disponíveis.
3. Consultar informações da corrida por meio de uma API REST.
4. Configurar manualmente uma estratégia de corrida.
5. Executar uma simulação simplificada.
6. Comparar pelo menos dois cenários estratégicos.

Inicialmente, os resultados serão disponibilizados em formato JSON por meio da API e do Swagger UI.

### Modelo de simulação

O motor de simulação inicial utilizará um modelo matemático simplificado.

```text
tempo_de_volta =
    tempo_base_de_volta
    + penalidade_de_degradacao_do_pneu
    + penalidade_de_combustivel

tempo_total_de_corrida =
    soma_dos_tempos_de_volta
    + perda_no_pit_stop * quantidade_de_pit_stops
```

O modelo considerará:

- Tempo base de volta obtido de dados históricos ou valores configuráveis.
- Composto e idade dos pneus.
- Penalidades de degradação configuráveis.
- Efeitos simplificados de combustível, caso existam parâmetros disponíveis.
- Momento das paradas e perda estimada de tempo no pit lane.

Todos os valores modelados serão configuráveis e documentados.

**A primeira versão priorizará explicabilidade e testabilidade em vez de realismo físico.**

### Fora do escopo do MVP

- Cronometragem ao vivo e monitoramento em tempo real.
- Previsões profissionais de desempenho em corridas.
- Simulação de tráfego dinâmico e ultrapassagens.
- Safety car e mudanças dinâmicas de clima.
- Previsões baseadas em Machine Learning.
- Arquitetura de microsserviços e Kubernetes.
- Autenticação e suporte a múltiplos usuários.
- Aplicações frontend complexas.

Essas funcionalidades poderão ser consideradas em versões futuras, mas não são requisitos para o MVP.

## 04 / Fontes de dados

O projeto utilizará dados públicos de automobilismo.

| Fonte | Finalidade | Status |
|---|---|---|
| [OpenF1](https://openf1.org/docs/) | Sessões históricas, voltas, stints, pit stops, telemetria e clima | Candidata a fonte principal |
| [Jolpica-F1](https://github.com/jolpica/jolpica-f1) | Resultados históricos, temporadas, pilotos e circuitos | Fonte complementar |
| [FastF1](https://docs.fastf1.dev/) | Exploração especializada de dados de automobilismo e análises offline | Extensão opcional em Python |

**A disponibilidade dos dados não é garantida para todas as sessões ou endpoints.** A primeira etapa do desenvolvimento validará a cobertura, os campos disponíveis, as limitações e os termos de uso aplicáveis antes da seleção de uma corrida piloto.

### Classificação dos dados

A aplicação distinguirá dois tipos de informação:

**Dados importados**

- Sessões e circuitos.
- Pilotos e resultados.
- Tempos de volta e setores.
- Stints e compostos de pneus.
- Pit stops.
- Clima e telemetria, quando disponíveis.

**Dados modelados**

- Premissas de degradação dos pneus.
- Efeitos simplificados de combustível.
- Perda estimada no pit lane.
- Cálculos de cenários estratégicos.

Informações importadas e estimativas geradas pelo modelo deverão permanecer distinguíveis em toda a aplicação.

## 05 / Arquitetura

A arquitetura inicial seguirá o modelo de monólito modular.

```mermaid
flowchart TD
    A[APIs Públicas de Automobilismo] --> B[Integração de Dados]
    B --> C[Normalização]
    C --> D[(PostgreSQL)]

    E[API REST] --> F[Camada de Aplicação]
    F --> D
    F --> G[Motor de Estratégias]
    G --> H[Resultados da Simulação]
    H --> E
```

### Módulos de domínio planejados

| Módulo | Responsabilidade |
|---|---|
| `race` | Informações de corridas e eventos |
| `session` | Treinos, classificações e corridas |
| `driver` | Informações dos pilotos |
| `lap` | Dados de voltas e setores |
| `strategy` | Configuração manual de estratégias |
| `simulation` | Cálculos e comparações de estratégias |
| `integration` | Adaptadores para fontes externas de dados |
| `shared` | Componentes técnicos compartilhados |

A estrutura poderá evoluir conforme a complexidade do domínio aumentar.

O objetivo é manter as regras de negócio independentes das integrações externas e dos detalhes de persistência.

## 06 / Stack tecnológica

**Backend**

![Java](https://img.shields.io/badge/Java-0A0A0F?style=flat-square&logo=openjdk&logoColor=74A8FD)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0A0A0F?style=flat-square&logo=springboot&logoColor=74A8FD)
![Maven](https://img.shields.io/badge/Maven-0A0A0F?style=flat-square&logo=apachemaven&logoColor=74A8FD)

**Banco de dados e API**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![Flyway](https://img.shields.io/badge/Flyway-0A0A0F?style=flat-square&logoColor=74A8FD)
![OpenAPI](https://img.shields.io/badge/OpenAPI-0A0A0F?style=flat-square&logo=openapiinitiative&logoColor=74A8FD)

**Qualidade e DevOps**

![JUnit](https://img.shields.io/badge/JUnit_5-0A0A0F?style=flat-square&logo=junit5&logoColor=74A8FD)
![Mockito](https://img.shields.io/badge/Mockito-0A0A0F?style=flat-square&logoColor=74A8FD)
![Docker](https://img.shields.io/badge/Docker-0A0A0F?style=flat-square&logo=docker&logoColor=74A8FD)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0A0A0F?style=flat-square&logo=githubactions&logoColor=74A8FD)

**Cloud e Observabilidade**

![AWS](https://img.shields.io/badge/AWS-0A0A0F?style=flat-square&logo=amazonaws&logoColor=74A8FD)
![Terraform](https://img.shields.io/badge/Terraform-0A0A0F?style=flat-square&logo=terraform&logoColor=74A8FD)
![Datadog](https://img.shields.io/badge/Datadog-0A0A0F?style=flat-square&logo=datadog&logoColor=74A8FD)

*A stack acima representa as tecnologias planejadas. As dependências e versões serão definidas durante a implementação.*

## 07 / Roadmap

O projeto evoluirá de maneira incremental, priorizando o backend antes das extensões opcionais.

| Marco | Descrição | Prioridade |
|---|---|---|
| M0 | Descoberta e validação das fontes de dados | Core |
| M1 | Estrutura inicial do backend e banco de dados | Core |
| M2 | Ingestão e persistência de dados externos | Core |
| M3 | Modelagem de domínio e motor de estratégias | Core |
| M4 | API REST e MVP | Core |
| M5 | Frontend e BFF | Opcional |
| M6 | Qualidade, CI/CD, deploy em cloud e observabilidade | Core |
| M7 | Python, contratos de dados e pipeline local | Opcional |
| M8 | Plataforma de Dados AWS e DataOps | Opcional |
| M9 | Simulações avançadas e processamento distribuído | Opcional |

**Regra de escopo:** os marcos opcionais só começarão após a aplicação principal estar implementada, testada, implantada e documentada.

### Extensão futura de Engenharia de Dados

O projeto poderá evoluir para uma pequena plataforma analítica de dados:

```text
API Backend / Dados Públicos
          |
          v
      S3 Bronze
          |
          v
    Glue Data Catalog
          |
          v
      Glue Jobs
          |
          v
       S3 Silver
          |
          v
        Athena
          |
          v
   Insights Analíticos
```

Tecnologias potenciais:

- Python e pandas.
- Parquet e contratos de dados.
- Amazon S3.
- AWS Glue.
- Amazon Athena.
- IAM e serviços de segurança AWS.
- Terraform e GitHub Actions.
- CloudWatch e Datadog.

Essa extensão terá como foco qualidade dos dados, reprodutibilidade, idempotência, governança, observabilidade e controle de custos.

## 08 / Princípios de Engenharia

- **Simplicidade primeiro:** evitar infraestrutura desnecessária e abstrações prematuras.
- **Pensamento orientado ao domínio:** modelar conceitos de negócio antes de implementar as camadas técnicas.
- **Testabilidade:** as regras de negócio devem ser testáveis de forma independente.
- **Integridade dos dados:** validar dados externos antes de persistir ou processar.
- **Reprodutibilidade:** as mesmas entradas e a mesma versão do modelo devem produzir os mesmos resultados.
- **Observabilidade:** tornar o comportamento e as falhas da aplicação visíveis.
- **Premissas explícitas:** distinguir fatos importados de valores estimados.
- **Evolução incremental:** introduzir complexidade somente quando houver uma necessidade real.

## 09 / Desenvolvimento

O projeto está atualmente na fase de planejamento e descoberta.

As instruções de implementação serão adicionadas conforme a estrutura inicial da aplicação, a configuração do banco de dados e o ambiente de desenvolvimento estiverem disponíveis.

### Ambiente local planejado

- Java LTS.
- Maven.
- PostgreSQL.
- Docker.
- Git.

### Checklist inicial

- [ ] Validar a primeira fonte de dados.
- [ ] Selecionar uma corrida histórica piloto.
- [ ] Documentar endpoints e contratos de dados.
- [ ] Definir dados importados versus dados modelados.
- [ ] Criar a aplicação Spring Boot.
- [ ] Configurar PostgreSQL e Flyway.
- [ ] Implementar o primeiro fluxo vertical.
- [ ] Adicionar testes automatizados e CI.

## 10 / Status do projeto

```text
STINTLAB — REGISTRO DE DESENVOLVIMENTO

[M0] Descoberta de dados          PENDENTE
[M1] Estrutura do backend         PENDENTE
[M2] Ingestão de dados            PENDENTE
[M3] Motor de estratégias         PENDENTE
[M4] MVP da API                   PENDENTE
[M6] Cloud e operação             PENDENTE

PRÓXIMA AÇÃO:
Validar a cobertura dos dados e selecionar a corrida piloto.
```

**Meta:** primeira versão do backend — setembro de 2027.

O roadmap é um guia de desenvolvimento, não um compromisso de entregar todas as funcionalidades opcionais até essa data.

## 11 / Referências

- [Documentação OpenF1](https://openf1.org/docs/)
- [OpenF1 GitHub](https://github.com/openf1/openf1)
- [Jolpica-F1 API](https://api.jolpi.ca/ergast/f1/)
- [Jolpica-F1 GitHub](https://github.com/jolpica/jolpica-f1)
- [Documentação FastF1](https://docs.fastf1.dev/)
- [Documentação Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Documentação PostgreSQL](https://www.postgresql.org/docs/)

---

<div align="center">

```text
// STINTLAB.exe — END OF README
// analyze the data.
// understand the race.
// engineer the strategy.
```

<sub>Construído com curiosidade, princípios de engenharia e paixão pelo automobilismo.</sub>

**ibtriz.exe** · 2027

</div>
