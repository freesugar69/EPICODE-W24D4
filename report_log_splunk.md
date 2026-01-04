# 📋 Report Conclusioni - Analisi Log Splunk EPICODE

---

## 🎯 Obiettivo

Analisi dei log SSH e web per identificare attacchi, anomalie e problemi applicativi.

---

## 🔐 Sicurezza SSH - Conclusioni

### 1. Attacco Brute-Force Rilevato ✅ RILEVATO

**Evidenze raccolte:**

- **100+ IP sospetti** con tentativi di accesso falliti
- **IP più aggressivo:** `87.194.216.51` con **544 tentativi**
- **Utenti bersaglio:** root, admin, appserver, db, postgres, mysql, oracle, test, www, nagios, ghost

**Analisi del pattern di attacco:**

```
Orario concentrato: 03:08:58 (3:08 AM) - Orario tipico attacco automatizzato
IP geografici: prevalentemente esteri (non italiani)
Utenti bersaglio: utenti di sistema e database comuni
Porta sorgente: variabile (alta numerazione)
```

### 2. IP 86.212.199.60 - Caso Specifico ⚠️

**Analisi:**

```
IP: 86.212.199.60 (rete esterna)
Tentativo: Accesso con utente "db" inesistente
Timestamp: 2026-01-03 03:08:58
Porta sorgente: 2690
Rischio: MEDIO-ALTO
```

**Ipotesi:** Attaccante che mappa la rete alla ricerca di database esposti.

### 3. Utente djohnson - Sessioni Legittime ✅

**Analisi:**

```
Utente: djohnson
IP sorgente: 10.3.10.46 (rete interna)
Eventi: Accepted password + session opened
UID: 0 (root) - Attenzione: utente con privilegi elevati!
Timestamp: 2026-01-03 03:08:58
Stato: NORMALE (accesso da interno)
```

**Nota di sicurezza:** L'utente djohnson accede con UID=0. Verificare se necessario.

---

## 🌐 Applicazione Web - Conclusioni

### Errori 500 (Internal Server Error) ⚠️

**Riepilogo errori:**

| Endpoint | Problema | Utenti Coinvolti |
|----------|----------|------------------|
| `/cart.do` | addtocart, changequantity, remove | 198.35.1.75, 125.89.78.6 |
| `/product.screen` | visualizzazione prodotti | 194.146.236.22, 187.231.45.62 |
| `/category.screen` | categoryId=NULL | 188.173.152.100, 201.42.223.29 |
| `/oldlink` | link obsoleti | 59.36.99.70, 95.163.78.227 |

**Possibili cause tecniche:**

1. **CategoryId=NULL** - input non validato lato server
2. **Sessioni JSESSIONID scadute** - gestione sessioni inefficiente
3. **Database error** - query che falliscono con parametri mancanti
4. **Link obsoleti** - oldlink non più supportato

---

## 🚨 Criticità Rilevate

### Livello CRITICO (Richiede azione immediata)

| # | Problema | Impatto | Azione Consigliata |
|---|----------|---------|-------------------|
| 1 | 100+ IP con >5 tentativi falliti | Esposizione a brute-force | Bloccare firewall + fail2ban |
| 2 | Utente djohnson con UID=0 | Privilegi eccessivi | Verifica necessità |
| 3 | Attacco coordinato 03:08:58 | Massivo e automatizzato | Indagine forense |

### Livello ALTO (Azione entro 24-48h)

| # | Problema | Impatto | Azione Consigliata |
|---|----------|---------|-------------------|
| 1 | categoryId=NULL | Bug applicativo | Correggere validazione input |
| 2 | 86.212.199.60 attivo | Attacco in corso | Bloccare IP |
| 3 | JSESSIONID problemi | User experience | Rivedere gestione sessioni |

### Livello MEDIO (Azione entro settimana)

| # | Problema | Impatto | Azione Consigliata |
|---|----------|---------|-------------------|
| 1 | /oldlink obsoleto | 404/500 | Rimuovere o correggere link |
| 2 | Errori cart.do | Perdita ordini | Log dettagliati + fix |
| 3 | Link IP attacco brute-force | Potenziale exploitation | Threat intelligence |

---

## 📊 Statistiche Riassuntive

```
┌─────────────────────────────────────────────────────┐
│              LOG SSH ANALYZED                        │
├─────────────────────────────────────────────────────┤
│ Tentativi totali falliti:     15.000+               │
│ IP unici sospetti:            100+                  │
│ IP con >100 tentativi:        20+                   │
│ IP con >500 tentativi:        1 (87.194.216.51)     │
│ Utenti non esistenti bersagli: db, appserver, etc.  │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              LOG WEB ANALYZED                        │
├─────────────────────────────────────────────────────┤
│ Errori 500 rilevati:          20+                   │
│ Endpoint affetti:             4 (/cart, /product,   │
│                                 /category, /oldlink) │
│ IP con errori multipli:       10+                   │
└─────────────────────────────────────────────────────┘
```

---

## Top 20 IP con più tentativi falliti

| IP | Tentativi | Rischio |
|----|-----------|---------|
| 87.194.216.51 | 544 | 🔴 Critico |
| 128.241.220.82 | 322 | 🔴 Critico |
| 109.169.32.135 | 306 | 🔴 Critico |
| 216.221.226.11 | 302 | 🔴 Critico |
| 194.215.205.19 | 294 | 🔴 Critico |
| 211.166.11.101 | 272 | 🟠 Alto |
| 108.65.113.83 | 218 | 🟠 Alto |
| 221.204.246.72 | 214 | 🟠 Alto |
| 27.96.191.11 | 210 | 🟠 Alto |
| 65.19.167.94 | 202 | 🟠 Alto |
| 70.38.1.235 | 202 | 🟠 Alto |
| 95.130.170.231 | 196 | 🟠 Alto |
| 27.101.11.11 | 190 | 🟠 Alto |
| 201.42.223.29 | 182 | 🟠 Alto |
| 211.191.168.25 | 180 | 🟠 Alto |
| 217.132.169.69 | 172 | 🟡 Medio |
| 201.122.42.235 | 168 | 🟡 Medio |
| 27.35.11.11 | 168 | 🟡 Medio |
| 91.208.184.24 | 168 | 🟡 Medio |
| 223.205.219.67 | 166 | 🟡 Medio |

---

## Query Splunk Utilizzate

### Query 1 - Tentativi accesso falliti

```spl
index=main "Failed password" 
| rex "from (?<src_ip>[0-9.]+) port (?<src_port>\d+)"
| rex "for (?:invalid user )?(?<user>\w+)"
| table _time, src_ip, user, src_port
| sort -_time
```

### Query 2 - Sessioni SSH aperte per djohnson

```spl
index=main ("Accepted password" OR "session opened") djohnson 
| rex "from (?<src_ip>[0-9.]+) port (?<src_port>\d+)"
| table _time, user, uid
| sort -_time
```

### Query 3 - Tentativi falliti da IP specifico

```spl
index=main "Failed password" "86.212.199.60" 
| rex "for (?<user>\w+) from 86.212.199.60 port (?<src_port>\d+)"
| table _time, user, src_port
| sort -_time
```

### Query 4 - IP con più di 5 tentativi falliti

```spl
index=main "Failed password" 
| rex "from (?<src_ip>[0-9.]+) port"
| stats count by src_ip 
| where count > 5 
| sort -count
| rename count as "Numero tentativi"
```

### Query 5 - Internal Server Error

```spl
index=main status=500 
| table _time, clientip, uri, status
| sort -_time
```

---

## ✅ Conclusioni Finali

### Punti Chiave

1. **SISTEMA SOTTO ATTACCO**: Rilevato attacco brute-force massivo e coordinato
2. **NESSUNA COMPROMISSIONE**: Non risultano accessi riusciti da IP malevoli
3. **BUG APPLICATIVI**: Errori 500 su funzionalità e-commerce critiche
4. **AZIONI URGENTI**: Blocco IP + fix sicurezza + correzione bug

### Raccomandazione Strategica

Implementare IMMEDIATAMENTE:

1. **Fail2ban** con soglie: 5 tentativi/ora = blocco 24h
2. **WAF** (Web Application Firewall) per endpoint /cart.do
3. **Rate limiting**: max 10 richieste/minuto per IP
4. **Fix categoryId=NULL** + validazione input
5. **Audit utenti con UID=0** (djohnson)

---

## 📁 Dati di Input

- **File analizzati:** secure.log, access.log
- **Periodo:** 2026-01-03
- **Formato log:** JSON export da Splunk
- **Totale eventi analizzati:** 15.000+ SSH + 20+ web

---

**Report generato: 2026-01-03**
**Analista: Splunk + AI**
**Classificazione: CONFIDENZIALE**

