# Usare linkedin-mcp da Hermes Agent in Docker

Due container condividono il volume `linkedin-data`, dove resta il token LinkedIn:

| Servizio | Funzione | Indirizzo |
|---|---|---|
| `auth` | Pagina di login LinkedIn | `http://localhost:8000/auth/linkedin` (solo dal PC) |
| `mcp` | Strumenti per Hermes | `http://linkedin-mcp:8001/mcp` (solo dalla rete Docker `hermes-net`) |

## Prerequisiti

- Hermes attivo in un container chiamato `hermes`.
- Un'app su <https://www.linkedin.com/developers/apps> con i prodotti **Sign In with LinkedIn** e **Share on LinkedIn**, e questo redirect URI autorizzato: `http://localhost:8000/auth/linkedin/callback`.

## Installazione

1. Copia `.env.example` in `.env` e compila Client ID, Client Secret e `SESSION_SECRET` (una stringa casuale lunga).

2. Avvia i due servizi dalla cartella del progetto:

   ```bash
   docker compose up -d --build
   ```

3. Apri <http://localhost:8000/auth/linkedin> e accedi. Attendi "Authentication successful!".

4. Collega Hermes alla rete:

   ```bash
   docker network connect hermes-net hermes
   ```

5. Registra il server. Alla domanda sull'autenticazione rispondi `n`:

   ```bash
   docker exec -it hermes hermes mcp add linkedin --url http://linkedin-mcp:8001/mcp
   ```

6. Verifica che risultino due strumenti:

   ```bash
   docker exec hermes hermes mcp test linkedin
   ```

## Da sapere

- **I post sono pubblici e immediati.** Il server non ha bozze né conferma. Chiedi a Hermes di mostrarti il testo prima di pubblicare, oppure disattiva il server finché non serve (`enabled: false` in `mcp_servers.linkedin`).
- **Non pubblicare la porta 8001**: l'endpoint MCP non ha autenticazione. Ogni container su `hermes-net` può pubblicare a tuo nome.
- **Login scaduto:** se Hermes riceve "LinkedIn login expired", ripeti il passo 3. Non serve riavviare nulla.
- **Se ricrei il container `hermes`**, ripeti il passo 4 o aggiungi `--network hermes-net` al suo `docker run`.
- **Mantieni il volume:** `docker compose down -v` cancella anche il login LinkedIn.
