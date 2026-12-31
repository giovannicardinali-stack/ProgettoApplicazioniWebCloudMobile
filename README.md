# piattaforma per la gestione di progetti e task

## Architettura 

```mermaid
flowchart TB
    USER(["User / Browser"])

    subgraph FRONTEND["FRONTEND"]
        direction LR
        REACT["React"]
        NGINX["Nginx<br/>Web Server & Reverse Proxy"]
        REACT --> NGINX
    end

    subgraph BACKEND["BACKEND"]
        direction TB
        JAVA["Java"]
        SPRING["Spring Boot<br/>REST API"]
        JAVA --> SPRING
    end

    subgraph DATABASE["DATA LAYER"]
        direction LR
        POSTGRES[("PostgreSQL")]
        REDIS[("Redis")]
    end

    USER -->|"HTTP"| NGINX
    NGINX -->|"/api/*"| SPRING
    SPRING --> POSTGRES
    SPRING --> REDIS

    style FRONTEND fill:#e8f1ff,stroke:#4b83c5,color:#17365d
    style BACKEND fill:#e8f5e9,stroke:#4d9b61,color:#1b4332
    style DATABASE fill:#fff4df,stroke:#d69e36,color:#754c00
```

## Scelte Progettuali:
- Backend (Spring Boot): Scelto per la sua robustezza, la facilità di integrazione con database relazionali e la gestione sicura dell'autenticazione tramite token JWT.
- Frontend (React + TypeScript): Utilizzato per creare un'interfaccia utente reattiva, modulare e performante, sfruttando componenti riutilizzabili.
-Persistenza (PostgreSQL): Database relazionale utilizzato per garantire l'integrità dei dati relativi a utenti, progetti e task.
- Containerizzazione (Docker): L'intero ambiente è configurato con Docker Compose per garantire che l'applicazione sia facilmente avviabile su qualsiasi macchina senza configurazioni manuali complesse.

## Pre-requisiti
1) Docker
2) Docker compose

## Istruzioni di Build e Run:

### 1. Clonare il repository:
```bash
git clone [https://github.com/giovannicardinali-stack/ProgettoApplicazioniWebCloudMobile]
```
### 2. Configurazione:

Copiare il file .env.example e rinominarlo in .env modificando i campi per le variabili di ambiente

## Avvio dei servizi:
Eseguire il comando dalla cartella principale:

```bash
docker compose up --build
```

Accesso all'applicazione:

Frontend: http://localhost:3000

Backend API: http://localhost:8080


link pubblico: http://167.233.211.211:3000/

### Credenziali di test
- Dipendente:
  - username: dipendente
  - password: dipendente;
- Admin:
  - username: admin
  - password: admin

## Pipeline
Questo progetto utilizza un sistema di **Continuous Deployment (CD)** automatizzato tramite **GitHub Actions**.
