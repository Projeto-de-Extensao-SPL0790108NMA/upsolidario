# Up Solidário: Plataforma de Doações Gamificada 🏆

[![Status do Build](https://img.shields.io/badge/build-passing-brightgreen)](https://www.upsolidario.com.br/)
[![Licença](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)
[![Tecnologia](https://img.shields.io/badge/backend-Python%20%7C%20Django-blueviolet)](https://www.djangoproject.com/)
[![Hospedagem](https://img.shields.io/badge/hospedagem-Fly.io-important)](https://fly.io/)

[cite_start]O **Up Solidário** é um marketplace social que conecta ONGs, instituições sociais e doadores através de uma plataforma gamificada e transparente[cite: 291]. [cite_start]O projeto visa resolver o problema da falta de confiança no setor de doações, oferecendo um ecossistema onde o impacto de cada contribuição é visível e o ato de doar é transformado numa experiência recompensadora e contínua[cite: 359, 362].

Este repositório contém o código-fonte do **backend** da aplicação, construído como uma API RESTful.

## ✨ Visão e Diferenciais

* **Qual a nossa tecnologia inovadora?** A nossa inovação reside na **combinação de Gamificação, Transparência Radical e Matching Inteligente (IA)** para resolver o problema social da desconfiança. Nós não apenas processamos doações, nós criamos uma jornada de engajamento contínuo.
* **O que nos difere dos demais?** Enquanto outras plataformas focam na **transação**, o Up Solidário foca na **relação**. Combatemos a desconfiança na raiz com relatórios de impacto obrigatórios e transformamos a doação num hábito através da gamificação, criando uma conexão pessoal entre o doador e a causa.
* **Porque devem escolher a nossa aplicação?** Porque oferecemos algo que nenhuma outra plataforma integra de forma completa: a **certeza de que a sua ajuda faz a diferença** e uma experiência que o faz querer continuar a ajudar.

## 🏛️ Arquitetura do Sistema

A arquitetura do Up Solidário foi projetada para ser moderna, escalável e segura. A solução é desacoplada, consistindo num Backend robusto que serve uma API RESTful para diferentes Frontends.

```mermaid
graph TD
    subgraph "Utilizadores"
        U_Doador["<i class='fa fa-user'></i> Doador"]
        U_ONG["<i class='fa fa-building'></i> ONG / Admin"]
    end

    subgraph "Frontend"
        F_Mobile["📱 App Mobile <br> (React Native)"]
        F_Web["💻 Portal Web <br> (Next.js)"]
    end

    subgraph "Backend na Nuvem (Fly.io)"
        B_API["<i class='fa fa-server'></i> API Django REST <br> (Python / Gunicorn)"]
        B_DB["<i class='fa fa-database'></i> Base de Dados <br> (PostgreSQL)"]
    end
    
    subgraph "Serviços Externos"
        S_Stripe["<i class='fa fa-credit-card'></i> Stripe <br> (Pagamentos)"]
    end

    U_Doador --> F_Mobile
    U_ONG --> F_Web

    F_Mobile -- "Pedidos API (HTTPS)" --> B_API
    F_Web -- "Pedidos API (HTTPS)" --> B_API

    B_API -- "Lê/Escreve Dados" --> B_DB
    B_API -- "Cria Sessão de Pagamento" --> S_Stripe
    S_Stripe -- "Webhook de Confirmação" --> B_API
```

## 🗃️ Estrutura do Banco de Dados

O nosso esquema de dados é centrado no modelo `User` e foi projetado para ser relacional e eficiente.

```mermaid
erDiagram
    User {
        int id PK "ID do Utilizador"
        string username
        string email
        string type "DOADOR, ONG, ADMIN"
    }
    NGO {
        int user_id PK, FK "ID do Utilizador (Chave Estrangeira)"
        string nome
        string cnpj
        string status_verificacao
    }
    Campaign {
        int id PK "ID da Campanha"
        int ngo_id FK "ID da ONG (Chave Estrangeira)"
        string titulo
        decimal meta
        decimal arrecadado
    }
    Donation {
        int id PK "ID da Doação"
        int user_id FK "ID do Doador (Chave Estrangeira)"
        int campaign_id FK "ID da Campanha (Chave Estrangeira)"
        decimal valor
        string status "PENDENTE, CONFIRMADA"
    }
    PointEvent {
        int id PK "ID do Evento de Pontos"
        int user_id FK "ID do Utilizador (Chave Estrangeira)"
        int points
        string reason
    }
    Badge {
        int id PK "ID da Medalha"
        string name
        string description
    }
    UserBadge {
        int id PK "ID da Conquista"
        int user_id FK "ID do Utilizador (Chave Estrangeira)"
        int badge_id FK "ID da Medalha (Chave Estrangeira)"
    }

    User ||--o{ Donation : "faz"
    User ||--o{ PointEvent : "ganha"
    User ||--o{ UserBadge : "conquista"
    User ||--|| NGO : "é um"
    NGO ||--o{ Campaign : "cria"
    Campaign ||--o{ Donation : "recebe"
    Badge ||--o{ UserBadge : "é atribuída em"
````

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído com um conjunto de tecnologias modernas e robustas, escolhidas para garantir performance, segurança e escalabilidade.

* **Backend:**
    * **Linguagem:** Python
    * **Framework:** Django & Django REST Framework (DRF)
* **Base de Dados:**
    * **Sistema:** PostgreSQL com a extensão PostGIS para futuras funcionalidades de geolocalização.
* **DevOps & Hospedagem:**
    * **Containerização:** Docker
    * **Servidor de Produção:** Gunicorn
    * **Plataforma de Deploy:** Fly.io
* **Integrações & Ferramentas:**
    * **Pagamentos:** Stripe (com Webhooks)
    * **Documentação de API:** drf-spectacular (Swagger UI / ReDoc)
* **Frontend (Planeado):**
    * **Linguagem:** JavaScript / TypeScript
    * **Frameworks:** React Native (Mobile) & Next.js (Web)

## 🚀 Começando (Ambiente Local)

Siga estes passos para configurar e executar o projeto na sua máquina local.

### Pré-requisitos
* [Docker](https://www.docker.com/products/docker-desktop/)
* [Docker Compose](https://docs.docker.com/compose/install/)

### Configuração
1.  **Clone o Repositório**
    ```bash
    git clone [https://github.com/seu-usuario/up-solidario.git](https://github.com/seu-usuario/up-solidario.git)
    cd up-solidario
    ```

2.  **Configure as Variáveis de Ambiente**
    * Crie uma cópia do ficheiro `.env.example` (se existir) e renomeie-a para `.env`.
    * Preencha todas as variáveis de ambiente no ficheiro `.env` com as suas chaves (Stripe, Django `SECRET_KEY`, etc.).

3.  **Suba os Contentores Docker**
    * Este comando irá construir as imagens e iniciar todos os serviços (API, base de dados, cache, etc.).
    ```bash
    docker-compose up -d --build
    ```

4.  **Execute as Migrações da Base de Dados**
    * Este comando cria todas as tabelas necessárias na base de dados.
    ```bash
    docker-compose exec api python manage.py migrate
    ```

5.  **Crie um Super-Utilizador**
    * Crie uma conta de administrador para aceder ao painel do Django.
    ```bash
    docker-compose exec api python manage.py createsuperuser
    ```

6.  **Pronto!**
    * A sua API está a correr e acessível em `http://localhost:8000/api/`
    * O painel de administração do Django está em `http://localhost:8000/painel-secreto/` (ou o URL que definir).

## ✅ Executando os Testes

Para executar a nossa suite de testes automatizados e garantir a integridade do código:
```bash
docker-compose run --rm api python manage.py test
```

## 📚 Documentação da API

A documentação da nossa API é gerada automaticamente com o `drf-spectacular` e pode ser acedida através de duas interfaces interativas quando o servidor local está a correr:

* **Swagger UI:** `http://localhost:8000/api/docs/`
* **ReDoc:** `http://localhost:8000/api/redoc/`

## ☁️ Ambiente de Produção

A aplicação está implantada e acessível publicamente através do Fly.io.

* **URL da Aplicação:** [https://www.upsolidario.com.br/](https://www.upsolidario.com.br/)
* **URL do Painel de Admin:** [https://www.upsolidario.com.br/painel-secreto/](https://www.upsolidario.com.br/painel-secreto/)
* **URL da Documentação:** [https://www.upsolidario.com.br/api/docs/](https://www.upsolidario.com.br/api/docs/)
