# CannHub · case de produto e arquitetura

> Plataforma de cannabis medicinal que conecta pacientes, médicos, advogados, associações, lojas e instrutores num mesmo ambiente, com verificação de identidade, compliance médico e IA.

Este repositório documenta o que construí na CannHub como **CEO e builder**, de dezembro de 2025 a julho de 2026. O código-fonte é privado; aqui estão o produto, os números, a arquitetura e as decisões que tomei.

<sub>English summary at the end.</sub>

---

## Números

| | |
|---|---|
| Período | dez/2025 a jul/2026 (8 meses) |
| Commits | **2.192** |
| Pull requests | **349** |
| Páginas (Next.js App Router) | 286 |
| Rotas de API | 513 |
| Migrations de banco | 279 (cerca de 370 tabelas criadas) |
| Arquivos de teste | 330 unitários/integração (TS), 45 em Python, 51 suítes E2E |
| Workflows de CI | 42 |
| Decisões de arquitetura registradas (ADRs) | 82 |

## O produto

Todo usuário entra como **membro** e desbloqueia outras jornadas conforme comprova credenciais. As verificações são independentes e acumuláveis: a mesma pessoa pode ser paciente e pesquisadora ao mesmo tempo.

| Jornada | Verificação |
|---|---|
| Membro | nenhuma |
| Paciente | CPF + selfie |
| Profissional de saúde | CRM / CRMV / CRP |
| Profissional jurídico | OAB |
| Especialista em cultivo | CREA / CRF |
| Pesquisador | instituição + documentos |
| Loja / fornecedor | documentos da empresa |
| Instrutor | documentos |
| Associação | documentos |
| Ativista | nenhuma |

Em cima disso:

- **Comunidade** com feed moderado por IA, grupos, stories e avaliações
- **Marketplace** com carrinho, checkout Mercado Pago (cartão recorrente e PIX), frete e painel do vendedor
- **Telemedicina** com teleconsultas por vídeo entre médico, paciente e jurídico
- **Academy** com cursos, progresso por aula, certificados verificáveis e repasse para instrutores
- **Módulo jurídico** com processos, pareceres e portal do cliente
- **Assistentes de IA**: Alma (assistente pessoal que se adapta à jornada), Sentinela (moderação), Athena (analytics e BI), Nexus (conexões e recomendação) e Themis (jurídico), orquestrados por um serviço próprio, o HubBrain

## Arquitetura

```mermaid
flowchart LR
    U[Usuário<br/>web e mobile] --> FE[Next.js 15 + React 19<br/>Netlify]
    FE --> API[513 rotas de API<br/>Zod + auth + rate limit]
    API --> DB[(Supabase Postgres<br/>RLS por papel)]
    API --> MP[Mercado Pago<br/>Orders + recorrência + PIX]
    API --> HB[HubBrain<br/>FastAPI em Python · Render]
    HB --> LLM[Modelos de IA<br/>com circuit breaker e fallback]
    HB --> DB
    MP -- webhook HMAC --> API
    DB --> CRON[pg_cron<br/>jobs agendados]
    CRON --> API
```

| Camada | Tecnologia |
|---|---|
| Front-end | Next.js 15 (App Router), React 19, TypeScript, Tailwind 4, Zustand |
| Dados | Supabase Postgres com Row Level Security, Storage para documentos de verificação, Upstash Redis |
| IA | HubBrain (FastAPI) com agentes, protocolo entre agentes, memória e avaliação contínua de RAG |
| Pagamentos | Mercado Pago (Orders API, assinaturas, PIX), conciliação e repasses |
| Infra | Netlify (front), Render (HubBrain), Sentry, GitHub Actions |

## Decisões que valem destacar

**1. Regras que o CI não deixa quebrar.** Depois de uma auditoria interna, transformei os problemas recorrentes em gates obrigatórios: toda rota que altera dados precisa de validação Zod, autenticação e rate limit; código de produção não pode ter `console.log` solto; mudança em regra crítica exige documentação atualizada no mesmo PR; nenhuma rota pode passar de 400 linhas. Faturamento, saúde e middleware têm cobertura mínima de testes.

**2. Dinheiro tratado como dado crítico.** Comissão com uma única fonte de verdade, janelas de idempotência no checkout, webhooks validados por HMAC, repasse a vendedores protegido em camadas e conciliação que confere bruto = taxa + líquido.

**3. Compliance médico desde o desenho.** O produto foi pensado em torno de CFM 2.314/2022 (telemedicina), regras da ANVISA para cannabis e LGPD art. 11 (dados sensíveis de saúde). A verificação profissional é um bloqueio, não um aviso, e o fluxo de saúde depende da triangulação paciente, prescritor e fornecedor.

**4. IA que falha sem derrubar o produto.** Os assistentes passam por circuit breaker, cadeia de fallback e monitoramento de saúde. Quando o monitor começou a gerar falsos alarmes por instabilidade de rede entre provedores, adicionei retry limitado, histerese e uma mensagem de recuperação, com interruptores para desligar cada parte.

**5. Pragmatismo operacional.** Quando o GitHub Actions ficou indisponível por cobrança, migrei os jobs agendados para o `pg_cron` do próprio banco, registrei a decisão em ADR e mantive interruptores de emergência para os jobs financeiros.

## Como eu trabalhei

Construí a CannHub como uma operação de produto com IA. Eu definia produto, arquitetura e regras; agentes de IA (Claude Code) implementavam, testavam e documentavam. Para isso montei:

- **3 agentes com papéis fixos:** arquiteto (decisões que cruzam domínios), executor (implementação) e assistente rápido (tarefas pequenas)
- **20 skills de domínio** com instruções e referências, 6 delas invioláveis: pagamentos, regulatório médico, segurança e privacidade, contrato de entrada, observabilidade e governança de documentação
- **82 ADRs** para que cada decisão tivesse contexto e motivo registrados
- **Isolamento de sessões paralelas** por worktree, com um guard que bloqueia operações git destrutivas

A maior parte dos commits tem a IA como coautora. O trabalho que esses números mostram é o de definir o que construir, em que ordem, com quais regras, e garantir que o resultado fosse seguro para ir a produção.

## Por que o código é privado

A CannHub lida com dados de saúde, pagamentos e documentos de identidade, e o código pertence à empresa. Este case mostra o trabalho sem expor nada disso.

---

## English summary

CannHub is a medical cannabis platform connecting patients, doctors, lawyers, associations, shops and instructors, with identity verification, medical compliance (CFM, ANVISA, Brazil's LGPD) and AI assistants. As CEO and builder (Dec 2025 – Jul 2026) I took it to production: **2,192 commits, 349 pull requests, 286 pages, 513 API routes, 279 database migrations, 42 CI workflows and 82 architecture decision records**.

Stack: Next.js 15, React 19, TypeScript, Supabase Postgres with row-level security, a Python FastAPI AI orchestrator (HubBrain), Mercado Pago, Netlify and Render.

I worked AI-native: I owned product, architecture and the non-negotiable rules (payments, medical compliance, security, input validation, observability, documentation), and orchestrated AI agents to implement, test and document. The source code is private because it belongs to the company and handles health, payment and identity data.

**Ana Luiza Marcolina** · [LinkedIn](https://www.linkedin.com/in/ana-luiza-marcolina-66531b234/) · [GitHub](https://github.com/analuizamarcolina)
