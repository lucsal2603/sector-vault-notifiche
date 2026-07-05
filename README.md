# Sector Vault — timer notifiche

Questo repository fa **una sola cosa**: ogni 10 minuti chiama l'endpoint delle
notifiche di [Sector Vault](https://scia-lovat.vercel.app), che controlla se ci
sono news nuove e invia le notifiche push agli utenti iscritti.

Non contiene codice del sito. La chiave d'accesso all'endpoint è salvata come
**GitHub Secret** (`CRON_SECRET`), non è nel codice.

- Workflow: [.github/workflows/notifiche.yml](.github/workflows/notifiche.yml)
- Per lanciarlo a mano: scheda **Actions** → *Notifiche Sector Vault* → *Run workflow*.
