# cybersecurity-notes
Appunti di Ingegneria Informatica - Indirizzo Cybersecurity e analisi log
# 🛡️ Appunti di Cybersecurity — Analisi dei Log & Linux

Raccolta personale di comandi e concetti base per il percorso di **Ingegneria Informatica (Indirizzo Cybersecurity)**.

---

## 📂 1. Navigazione base nel terminale Linux

| Azione | Comando | Descrizione |
| :--- | :--- | :--- |
| Dove mi trovo | `pwd` | Mostra il percorso della cartella attuale |
| Elenca file | `ls -la` | Mostra tutti i file, inclusi quelli nascosti e i permessi |
| Cambia cartella | `cd /var/log` | Entra nella cartella dei registri (log) di sistema |
| Torna indietro | `cd ..` | Risale alla cartella precedente |
| Permessi Admin | `sudo [comando]` | Esegue il comando come SuperUser (amministratore) |

---

## 🔍 2. Lettura e Filtraggio dei Log (`tail` e `grep`)
* **Leggere le ultime 20 righe di un log:**
  ```bash
  tail -n 20 /var/log/auth.log
  ```
* **Monitorare un log in tempo reale (esci con `Ctrl + C`):**
  ```bash
  sudo tail -f /var/log/auth.log
  ```
* **Cercare tentativi di login falliti (ignorando maiuscole/minuscole):**
  ```bash
  sudo grep -i "Failed" /var/log/auth.log
  ```
* **Verificare se un attaccante è riuscito a entrare:**
  ```bash
  sudo grep -i "Accepted" /var/log/auth.log
  ```
* **Cercare attacchi web (SQL Injection o Path Traversal) nei log Apache:**
  ```bash
  grep -E "OR '1'='1|\.\./" /var/log/apache2/access.log
  ```

---

## 🧱 3. Risposta agli Incidenti (Firewall)
* **Bloccare manualmente un IP sospetto con UFW:**
  ```bash
  sudo ufw deny from 185.220.101.42
  ```
* **Fail2Ban:** Servizio automatico che legge `auth.log` e banna temporaneamente gli IP che superano una soglia di tentativi di accesso falliti (*Brute Force*).
