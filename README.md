<p><img src="assets/banner.svg" alt="Olá, eu sou Márcio Cabreira, Principal Solutions Architect" width="100%"></p>

<div align="center">

**São Paulo, Brasil · Plataforma e IA Generativa na Natura**

<a href="https://www.linkedin.com/in/marciocabreira/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="28"></a>
<a href="https://aws.amazon.com/pt/blogs/aws-brasil/saiba-porque-a-natura-migrou-seus-clusters-kubernetes-para-eks"><img src="assets/btn-aws.svg" alt="Case no blog da AWS" height="28"></a>
<a href="#produtos-que-estou-construindo"><img src="assets/btn-produtos.svg" alt="Produtos" height="28"></a>

</div>

Comecei em 2004 instalando servidores e passei **mais de 8 anos como SRE** nos sistemas da Natura. Hoje cuido da arquitetura de plataforma e IA Generativa da empresa. Fora do trabalho, construo produtos com IA, do banco de dados à tela.

## Contribuições open source

Propus uma consulta para o [WAHA](https://github.com/devlikeapro/waha), API aberta para WhatsApp: saber quem pode ver os status publicados por um número. Ela envolve dois projetos.

- **[WAHA #2448](https://github.com/devlikeapro/waha/pull/2448)** · TypeScript · endpoint `GET /api/{session}/status/privacy`, com testes
- **[GOWS Plus #31](https://github.com/devlikeapro/gows-plus/pull/31)** · Go · chamada gRPC somente leitura que busca essa configuração no WhatsApp

## Produtos que estou construindo

O código é privado, mas dá para mostrar o que fazem.

### BeautyPro

Gestão para consultoras de beleza independentes: estoque, vendas, clientes, financeiro e divulgação.

| O que faz | Como |
| --- | --- |
| Prevê a reposição | Calcula quando cada cliente vai precisar do produto de novo e se ajusta a cada recompra |
| Cria a divulgação | Gera com IA a imagem e o texto para as redes sociais |
| Atende por voz ou texto | A IA interpreta o pedido, o código decide, e toda venda pede confirmação |
| Isola cada empresa | Várias empresas no mesmo banco, com testes de isolamento que bloqueiam o deploy |

`Node.js` `PostgreSQL` `React` `Gemini` `Cloud Run` `GitHub Actions`

### LogicDocAI

Auditoria de comprovantes de entrega com IA. Confere assinaturas e extrai dados. A análise para na primeira etapa que aprova o documento, para não gastar IA à toa. Também é um servidor MCP: assistentes como o Claude podem auditar documentos diretamente.

## Cases e palestras

- **Agente de PR: Como Escalamos a Qualidade e a Revisão de Código com IA Generativa** · palestra no AWS Retail Symposium Brazil 2025
- **[Por que a Natura migrou seus clusters Kubernetes para o EKS](https://aws.amazon.com/pt/blogs/aws-brasil/saiba-porque-a-natura-migrou-seus-clusters-kubernetes-para-eks)** · artigo no blog da AWS, do qual sou coautor. Planejei e executei a migração

## Tecnologias

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" alt="Claude, MCP, AWS, Google Cloud, Kubernetes, Terraform, Docker, Kafka, Databricks, PostgreSQL, Node.js e React" width="100%">
</picture>
</p>

<details>
<summary><strong>Também trabalho com</strong></summary>

- **IA:** LiteLLM, Claude Code, agentes, RAG
- **Plataforma:** Oracle Cloud, Kong, serverless
- **Dados:** DynamoDB, ScyllaDB, MySQL Cluster, Elasticsearch
- **Middleware Oracle:** WebLogic, SOA Suite, Service Bus

</details>

## Atividade no GitHub

<p align="center"><a href="https://github.com/MCabreira#js-contribution-activity">Histórico de contribuições</a> · <a href="https://github.com/MCabreira/MCabreira/actions/workflows/snake.yml">Atualização diária</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/github-snake.svg">
  <img src="assets/github-snake.svg" alt="Cobrinha comendo as minhas contribuições no GitHub" width="100%">
</picture>

---

<p align="center"><strong>Quer trocar ideias sobre AI Gateway, MCP, agentes ou Kubernetes?</strong> <a href="https://www.linkedin.com/in/marciocabreira/">Estou no LinkedIn</a></p>

**In English:** Principal Solutions Architect at Natura (Brazil), working on generative AI platforms, cloud and mission-critical systems. 20+ years in tech.
