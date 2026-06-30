# IARTNET — Suite software

## Panoramica

IARTNET è un ecosistema multi-componente per la gestione e narrazione del patrimonio culturale AFAM (Accademia di Brera). La suite è composta da quattro repository deployabili separatamente, orchestrati da un reverse proxy Nginx.

## Componenti

| Repository | Ruolo | URL GitHub |
|------------|-------|------------|
| `iartnet_frontend` | Portale pubblico Nuxt 3 (SSR) | https://github.com/GPAManagementServices/iartnet_frontend |
| `iartnet_backoffice` | CMS Laravel/Filament + API `v1` | https://github.com/GPAManagementServices/iartnet_backoffice |
| `iartnet_ingestion` | API ingestion, master DB, IIIF P3, ETL | https://github.com/GPAManagementServices/iartnet_ingestion |
| `iartnet_proxy` | Reverse proxy Nginx + TLS + Certbot | https://github.com/GPAManagementServices/iartnet_proxy |

## Architettura logica

```
Utente → iartnet_proxy (TLS)
         ├─→ iartnet_frontend (Nuxt)
         ├─→ iartnet_backoffice (CMS API + Filament)
         ├─→ iartnet_ingestion (API + operatori)
         └─→ IIIF Image (Cantaloupe, stack ingestion)
```

## Prerequisiti

- Docker / Docker Compose
- Node.js 20+ e pnpm (frontend)
- PHP 8.4+ e Composer (backoffice, ingestion)
- PostgreSQL 16, Redis (ingestion)
- MariaDB (backoffice)

## Avvio rapido (ordine consigliato)

1. **Ingestion** — vedi `iartnet/README.md` nel repo ingestion (`iartnet/apps/api`).
2. **Backoffice** — `composer install`, `.env`, `php artisan migrate`.
3. **Frontend** — `pnpm install`, `.env` con URL CMS/ingestion/IIIF.
4. **Proxy** — configurare `env/proxy.*.env`, deploy con `scripts/deploy-proxy.sh`.

## Ambienti

| Ambiente | Frontend | CMS | Ingestion | IIIF |
|----------|----------|-----|-----------|------|
| STG | `iartnet.gpams.it` | `cms.gpams.it` | `ingestion.gpams.it` | `iiif.gpams.it` |
| PROD | `iartnet.it` | `cms.iartnet.it` | `ingestion.iartnet.it` | `iiif.iartnet.it` |

## Licenza

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later).

Copyright (c) 2026 Accademia di Brera / GPA Management Services.

Vedi `LICENSE` in ciascun componente della suite.

## Metadata catalogo

File [publiccode.yml](publiccode.yml) con `applicationSuite` e riferimenti ai quattro componenti.  
La pubblicazione iniziale **non include codice IPA** né dichiarazione di riuso PA. Per l’attivazione futura, vedi la documentazione interna di audit (`PUBLICCODE_IPA_DEFERRED.md` nel percorso clone `_audit/`).

## Segnalazione vulnerabilità

Vedi `SECURITY.md` in ciascun componente; per ingestion: `security@gpams.it`.
