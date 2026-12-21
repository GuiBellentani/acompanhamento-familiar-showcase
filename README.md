# 📋 Sistema de Acompanhamento Familiar e Prevenção à Evasão Escolar

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0.7-092E20?style=for-the-badge&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-3.17-ff1709?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.1_PWA-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

Plataforma web **Offline-First (PWA)** desenvolvida para digitalizar e centralizar o acompanhamento socioassistencial de famílias, crianças e adolescentes em situação de vulnerabilidade, conectando visitas domiciliares em campo, encaminhamentos intersetoriais, monitoramento de frequência escolar e geração automatizada de documentos oficiais.

---

## 🎯 Problema de Negócio Resolvido

Equipes técnicas que atuam em campo (visitas domiciliares em áreas com conectividade instável) frequentemente dependem de formulários físicos em papel, planilhas desconectadas e registros manuais que dificultam o rastreamento contínuo de casos.

Esta aplicação resolve esses gargalos ao oferecer:
- **Operação Offline-First:** técnicos registram atendimentos, visitas e fichas mesmo sem internet, com sincronização automática quando a conexão retorna.
- **Linha do Tempo Unificada:** consolidação cronológica de visitas, encaminhamentos para a rede de proteção, acionamentos e evoluções, com autoria auditável.
- **Motor de Alertas Preventivos:** identificação automática de casos sem atualização recente (180 dias), encaminhamentos sem retorno ou alertas críticos de frequência.
- **Exportação Documental Automatizada:** geração em memória de fichas cadastrais em PDF (layout paisagem padronizado), termos e planilhas gerenciais em Excel.

---

## 🏗️ Arquitetura e Fluxo de Funcionamento

```mermaid
flowchart TB
    subgraph Client ["Frontend PWA (React + TypeScript + Vite)"]
        UI["Interface Responsiva<br/>(Tailwind CSS + Recharts)"]
        IDB[("IndexedDB via Dexie.js<br/>Cache Local + Fila de Sync")]
        SW["Service Worker<br/>(Workbox)"]
    end

    subgraph API ["Backend REST (Django 6 + DRF)"]
        Auth["Autenticação JWT<br/>(SimpleJWT + Blacklist + Aprovação)"]
        Views["ViewSets + Optimistic<br/>Concurrency Mixin"]
        Alerts["Motor de Alertas<br/>Preventivos"]
        Docs["Gerador de PDF / XLSX<br/>(ReportLab + OpenPyXL)"]
    end

    DB[("PostgreSQL<br/>Banco Relacional")]

    UI <-->|"Leitura / Escrita Local"| IDB
    SW -->|"Cache de Assets"| UI
    UI -->|"HTTPS + Bearer JWT"| Auth
    IDB -->|"Sync Automático Online"| Views
    Auth --> Views
    Views --> Alerts
    Views --> Docs
    Views <-->|"ORM Django"| DB
```

---

## 🛠️ Stack Tecnológica e Decisões de Engenharia

### Backend
- **Django 6.0.7 + Django REST Framework 3.17.1:** API RESTful modularizada com `ModelViewSet`, filtros avançados (`SearchFilter`, `OrderingFilter`) e serializers dedicados para listagem e detalhamento.
- **SimpleJWT 5.5.1 com `token_blacklist`:** autenticação stateless com rotação de *refresh tokens* e revogação explícita no logout.
- **Controle de Concorrência Otimista (`OptimisticConcurrencyMixin`):** interceptação de requisições `PUT`/`PATCH` para evitar sobrescrita silenciosa de dados editados offline enquanto outro técnico atualizou o registro no servidor.
- **Geração de Documentos em Memória (`BytesIO`):** uso de **ReportLab 5.0** (PDFs com tabelas complexas e layout paisagem A4) e **OpenPyXL 3.1.5** (relatórios `.xlsx`), evitando acúmulo de arquivos temporários em disco.
- **Validação e Fluxo de Acesso:** validação matemática de CPF (módulo 11) no servidor e criação de contas com flag `is_active=False` até aprovação explícita por um gestor.

### Frontend
- **React 19.2 + TypeScript 6.0 + Vite 8.1:** SPA tipada com build otimizado e suporte PWA via `vite-plugin-pwa` (Workbox).
- **Offline-First com Dexie.js 4.4 (IndexedDB):** interceptors do **Axios** detectam falhas de rede/modo offline e enfileiram mutações localmente para reenvio pelo componente `SyncManager`.
- **Privacidade na Interface (LGPD):** mascaramento visual de dados sensíveis (CPF e NIS) nas telas de listagem sem impactar a busca indexada no backend.
- **Visualização de Dados:** gráficos interativos no Painel Gerencial com **Recharts 3.10** e captura de assinaturas digitais com `react-signature-canvas`.

---

## 📡 Exemplos de Entrada e Saída (Payloads Fictícios)

> Todos os dados abaixo são **100% fictícios e anonimizados** para fins de demonstração da API.

### 1. Cadastro de Novo Caso (`POST /api/educandos/`)

**Entrada (Request Body):**
```json
{
  "nome_completo": "Lucas Oliveira Santos",
  "data_nascimento": "2012-05-14",
  "cpf": "000.000.000-00",
  "nome_responsavel": "Maria Oliveira Santos",
  "telefone": "(11) 90000-0000",
  "escola": "E.E. Exemplo Municipal",
  "serie_ano": "7º Ano",
  "periodo_escolar": "manha",
  "status": "ativo"
}
```

**Saída (`201 Created`):**
```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "nome_completo": "Lucas Oliveira Santos",
  "idade": 14,
  "status": "ativo",
  "tecnico_nome": "Ana Paula (Técnico)",
  "criado_em": "2026-08-10T14:32:00-03:00"
}
```

### 2. Linha do Tempo Unificada (`GET /api/educandos/{id}/linha-do-tempo/`)

**Saída (`200 OK`):**
```json
[
  {
    "tipo": "visita_pcf",
    "subtipo": "acompanhamento",
    "titulo": "Visita Domiciliar — Acompanhamento do caso",
    "descricao": "Visita realizada com a responsável para alinhamento de retorno escolar.",
    "detalhe": "Situação: Família localizada",
    "data": "2026-08-15",
    "profissional": "Ana Paula Silva"
  },
  {
    "tipo": "evento",
    "subtipo": "encaminhamento",
    "titulo": "Encaminhamento — Unidade Básica de Saúde",
    "descricao": "Encaminhamento para avaliação multiprofissional.",
    "detalhe": "Status: Aguardando retorno",
    "data": "2026-08-12",
    "profissional": "Ana Paula Silva"
  }
]
```

---

## 🖼️ Demonstração

> **Nota para atualização do portfólio:** Crie uma pasta `docs/screenshots/` e substitua os placeholders abaixo pelas capturas reais do sistema (com dados fictícios/de teste).

| Tela | Preview |
|---|---|
| **Listagem e Alertas Preventivos** | `![Listagem de Casos](docs/screenshots/01-listagem-alertas.png)` |
| **Painel do Caso & Linha do Tempo** | `![Painel do Caso](docs/screenshots/02-painel-caso.png)` |
| **Painel Gerencial & Indicadores** | `![Painel Gerencial](docs/screenshots/03-painel-gerencial.png)` |
| **Quadro Situacional em PDF (A4 Paisagem)** | `![PDF Quadro Situacional](docs/screenshots/04-pdf-quadro.png)` |

---

## ⚙️ Configuração Local (Desenvolvimento)

1. **Backend:**
   ```bash
   cd backend
   python -m venv venv
   # Windows: venv\Scripts\activate | Linux/Mac: source venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env  # Preencha com suas credenciais locais
   python manage.py migrate
   python manage.py runserver
   ```

2. **Frontend:**
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local  # Configure VITE_API_URL=http://localhost:8000/api
   npm run dev
   ```

---

## 📄 Direitos Autorais

Todos os direitos reservados. Este repositório é exclusivamente para fins de demonstração técnica e portfólio; a cópia, redistribuição ou uso comercial não são autorizados.
