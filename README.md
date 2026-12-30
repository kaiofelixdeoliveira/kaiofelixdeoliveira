<div align="center">

<img alt="Kaio Felix de Oliveira — Senior Software Engineer · Java, Spring Boot, Kafka, AWS" src="https://raw.githubusercontent.com/kaiofelixdeoliveira/kaiofelixdeoliveira/main/assets/header.svg" width="100%" />

<p>
  <a href="https://www.linkedin.com/in/kaio-felix-oliveira/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:kaio.felix.oliveira.mail@gmail.com">
    <img alt="E-mail" src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://kaiofelixdeoliveira.github.io/">
    <img alt="Portfólio" src="https://img.shields.io/badge/Portf%C3%B3lio-111827?style=for-the-badge&logo=githubpages&logoColor=white" />
  </a>
</p>

</div>

Engenheiro de software sênior em **sistemas financeiros de missão crítica**. Construo e lidero a construção de backends que precisam ficar de pé: alto volume, integrações assíncronas e times que mudam ao longo do caminho. Minha régua não é "funcionou na minha máquina" — é entregar software que o próximo time consegue evoluir.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ Arquitetura que sustenta o negócio</h3>
      Serviços em Java/Spring Boot com Clean Architecture, separando domínio de infraestrutura — trocar banco, fila ou provedor não vira um projeto de seis meses.
    </td>
    <td width="50%" valign="top">
      <h3>🔄 Integrações que não derrubam o sistema</h3>
      Comunicação assíncrona com Kafka e RabbitMQ: quando um serviço cai, a fila segura o baque em vez de o cliente ver erro.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 Entrega previsível</h3>
      Microsserviços em Kubernetes com entrega contínua via Argo CD (GitOps) e pipelines de CI/CD: menos "sexta-feira de subida", mais rotina.
    </td>
    <td width="50%" valign="top">
      <h3>🤝 Time mais forte do que quando cheguei</h3>
      Trade-offs documentados, code review como parte da entrega e mentoria de devs em início de carreira.
    </td>
  </tr>
</table>

---

## 🧩 Como eu construo

Uma arquitetura de referência que costumo aplicar — e que explica a maior parte dos repositórios aqui embaixo:

```mermaid
flowchart LR
    U["🌐 Web / 📱 Mobile"] -->|REST| GW["API Gateway"]
    GW --> SVC["Serviço de Domínio<br/>Spring Boot"]
    SVC -->|publica evento| K[("Apache Kafka")]
    K --> PROC["Processamento<br/>assíncrono"]
    K --> NOTIF["Notificações"]
    SVC --> DB[("PostgreSQL")]
    PROC --> DB
    LEG["Sistema legado"] <-->|SOAP| SVC
    SVC -.->|métricas e logs| OBS["Observabilidade"]

    classDef core fill:#0A66C2,stroke:#0A66C2,color:#fff
    classDef edge fill:#6E4AFF,stroke:#6E4AFF,color:#fff
    class SVC,PROC,NOTIF core
    class GW,K edge
```

| Princípio | Na prática |
| --- | --- |
| **O domínio não conhece o framework** | Se trocar Spring por outra coisa quebra a regra de negócio, o desenho está errado. |
| **Evento é contrato** | Mudança de payload é versionada — não é "ajuste rápido em produção". |
| **Idempotência não é opcional** | Consumidor de fila reprocessa mensagem. Sempre. Projete para isso. |
| **Legado se isola, não se xinga** | Camada anticorrupção sobre o SOAP, e o resto do sistema segue evoluindo. |
| **Teste é documentação executável** | Caso de uso sem teste não está pronto. |

➡️ Ver no código: [`clean-architeture-album`](https://github.com/kaiofelixdeoliveira/clean-architeture-album) · [`kafka-consumer`](https://github.com/kaiofelixdeoliveira/kafka-consumer) · [`starter-webservice-soap`](https://github.com/kaiofelixdeoliveira/starter-webservice-soap)

---

## ⚙️ Stack

| | |
| --- | --- |
| **Backend** | <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" /> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" /> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> |
| **Mensageria** | <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" /> <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" /> <img alt="REST e SOAP" src="https://img.shields.io/badge/REST%20%26%20SOAP-6E4AFF?style=flat-square&logo=swagger&logoColor=white" /> |
| **Cloud & DevOps** | <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" /> <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /> <img alt="Argo CD" src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" /> <img alt="Azure DevOps" src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white" /> <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" /> |
| **Observabilidade** | <img alt="Datadog" src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white" /> <img alt="Splunk" src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white" /> <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" /> <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" /> |
| **Dados** | <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" /> |
| **Front & Mobile** | <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" /> <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" /> |

---

## 📌 Projetos em destaque

| Projeto | O que é | Stack |
| --- | --- | --- |
| [**financial-ai**](https://github.com/kaiofelixdeoliveira/financial-ai) 🆕 | Agente de análise de crédito com IA: API, worker assíncrono com padrão outbox, revisão humana das propostas e infraestrutura na AWS como código, com deploy via OIDC. | `Python` `FastAPI` `Amazon Bedrock` `Terraform` `AWS ECS` |
| [**finoffer**](https://github.com/kaiofelixdeoliveira/finoffer) 🆕 | Laboratório de arquitetura de uma plataforma fictícia de ofertas financeiras: PRD, ADRs, RFCs e diagramas antes do código. MVP em definição. | `Python` `FastAPI` `LangGraph` `AWS` |
| [**clean-architeture-album**](https://github.com/kaiofelixdeoliveira/clean-architeture-album) ⭐ 10 | Referência prática de Clean Architecture em Java — separação de camadas, casos de uso e inversão de dependência. Meu repositório mais estrelado. | `Java` `Spring Boot` |
| [**kafka-producer**](https://github.com/kaiofelixdeoliveira/kafka-producer) · [**kafka-consumer**](https://github.com/kaiofelixdeoliveira/kafka-consumer) | Base de comunicação assíncrona com Apache Kafka: publicação e consumo de eventos prontos para reuso. | `Java` `Kafka` |
| [**rabbitmq-producer**](https://github.com/kaiofelixdeoliveira/rabbitmq-producer) · [**rabbitmq-consumer**](https://github.com/kaiofelixdeoliveira/rabbitmq-consumer) | Mesma ideia sobre AMQP: filas, consumidores e resiliência de mensagens com RabbitMQ. | `Java` `RabbitMQ` |
| [**azure-devops-pipeline**](https://github.com/kaiofelixdeoliveira/azure-devops-pipeline) | Pipeline de CI/CD no Azure DevOps para aplicações Java — build, testes e deploy automatizados. | `Azure DevOps` `Java` |
| [**projeto-contas**](https://github.com/kaiofelixdeoliveira/projeto-contas) | API de operações bancárias: consulta de saldo e transferência entre contas. | `Java` `Spring Boot` |
| [**starter-webservice-soap**](https://github.com/kaiofelixdeoliveira/starter-webservice-soap) | Ponto de partida para integração com web services SOAP — útil em cenários de legado. | `Java` `SOAP` |

> 🔭 **No que estou trabalhando agora:** o **MetaHealth AI**, um ecossistema de saúde e nutrição para doenças metabólicas raras — app em Flutter, painel web para nutricionistas e backend serverless na AWS (Lambda, DynamoDB, Cognito) — com apoio de IA no acompanhamento do paciente. Projeto da pós em Data Science & IA na FIAP; o código é privado. Domínio com regras de verdade, múltiplos clientes sobre o mesmo núcleo e dados que precisam estar certos, não só disponíveis.

---

## 📊 GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=kaiofelixdeoliveira&show_icons=true&hide_border=true&include_all_commits=true&theme=tokyonight" />
  <img alt="Estatísticas do GitHub de Kaio Felix" src="https://github-readme-stats.vercel.app/api?username=kaiofelixdeoliveira&show_icons=true&hide_border=true&include_all_commits=true" height="160" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=kaiofelixdeoliveira&layout=compact&langs_count=8&hide_border=true&theme=tokyonight" />
  <img alt="Linguagens mais usadas por Kaio Felix" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kaiofelixdeoliveira&layout=compact&langs_count=8&hide_border=true" height="160" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaiofelixdeoliveira/kaiofelixdeoliveira/output/github-snake-dark.svg" />
  <img alt="Cobrinha percorrendo o gráfico de contribuições" src="https://raw.githubusercontent.com/kaiofelixdeoliveira/kaiofelixdeoliveira/output/github-snake.svg" width="100%" />
</picture>

</div>

---

## 🤝 Vamos conversar

Aberto a trocas sobre **arquitetura de software, sistemas event-driven, plataforma e IA aplicada**.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Fale%20comigo%20no%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaio-felix-oliveira/)
[![E-mail](https://img.shields.io/badge/kaio.felix.oliveira.mail%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kaio.felix.oliveira.mail@gmail.com)

</div>

---

<details>
<summary><b>🇺🇸 Read this profile in English</b></summary>

<br/>

Senior software engineer in **mission-critical financial systems**. I build — and lead the building of — **backend systems that have to stay up**: high volume, asynchronous integrations, and teams that change along the way. My bar isn't "works on my machine"; it's shipping software the next team can actually evolve.

- 🏗️ **Architecture that supports the business** — Java/Spring Boot services on Clean Architecture, keeping domain and infrastructure apart, so swapping a database, a queue or a provider doesn't become a six-month project.
- 🔄 **Integrations that don't take the system down** — asynchronous messaging with Kafka and RabbitMQ: when a service fails, the queue absorbs it instead of the customer seeing an error.
- 🚀 **Predictable delivery** — microservices on Kubernetes with GitOps delivery through Argo CD and CI/CD pipelines.
- 🤝 **A stronger team than I found** — documented trade-offs, code review as part of delivery, and mentoring for junior developers.

**How I build:** the domain doesn't know the framework · an event is a contract · idempotency is not optional in a queue consumer · legacy gets isolated, not cursed at · tests are executable documentation.

**Stack:** `Java` · `Spring Boot` · `Node.js` · `Python` · `Kafka` · `RabbitMQ` · `REST & SOAP` · `AWS` · `Kubernetes` · `Argo CD` · `Docker` · `Terraform` · `Datadog` · `Azure DevOps` · `PostgreSQL` · `MySQL` · `MongoDB` · `TypeScript` · `React` · `Angular` · `Flutter`

**Featured projects:** [`financial-ai`](https://github.com/kaiofelixdeoliveira/financial-ai) (AI credit-analysis agent on AWS) · [`finoffer`](https://github.com/kaiofelixdeoliveira/finoffer) (architecture lab: PRD, ADRs, RFCs) · [`clean-architeture-album`](https://github.com/kaiofelixdeoliveira/clean-architeture-album) (Clean Architecture reference, my most starred repo) · [`kafka-producer`](https://github.com/kaiofelixdeoliveira/kafka-producer) / [`kafka-consumer`](https://github.com/kaiofelixdeoliveira/kafka-consumer) · [`rabbitmq-producer`](https://github.com/kaiofelixdeoliveira/rabbitmq-producer) / [`rabbitmq-consumer`](https://github.com/kaiofelixdeoliveira/rabbitmq-consumer) · [`azure-devops-pipeline`](https://github.com/kaiofelixdeoliveira/azure-devops-pipeline) · [`projeto-contas`](https://github.com/kaiofelixdeoliveira/projeto-contas) · [`starter-webservice-soap`](https://github.com/kaiofelixdeoliveira/starter-webservice-soap)

> 🔭 **Currently:** building **MetaHealth AI**, a health and nutrition ecosystem for rare metabolic diseases (Flutter app, web dashboard for dietitians, AWS serverless backend), using AI to support patient follow-up. Code is private.

Let's talk: [LinkedIn](https://www.linkedin.com/in/kaio-felix-oliveira/) · [kaio.felix.oliveira.mail@gmail.com](mailto:kaio.felix.oliveira.mail@gmail.com)

</details>
