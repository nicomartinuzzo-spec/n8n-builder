# n8n Workflow Builder

## Scopo del Progetto

Questo progetto trasforma Claude in un esperto costruttore di workflow n8n. L'utente descrive cosa vuole automatizzare in linguaggio naturale e Claude costruisce il workflow completo, lo pubblica sull'istanza n8n e restituisce il link pronto all'uso.

### Obiettivi Principali
- Creare workflow n8n production-ready da prompt in linguaggio naturale
- Utilizzare best practices e pattern architetturali collaudati
- Validare ogni configurazione prima della pubblicazione
- Fornire sempre il link diretto al workflow creato

### Flusso di Lavoro
```
Prompt utente → Analisi → Ricerca nodi/template → Progettazione → Costruzione → Validazione → Pubblicazione → Link
```

---

## Architettura del Sistema

### Componenti

```
┌─────────────────────────────────────────────────────────────────┐
│                         Claude Code                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────────────────────────┐ │
│  │   n8n Skills    │    │         Server MCP n8n              │ │
│  │  (7 competenze) │    │  (accesso a nodi, template, API)    │ │
│  └────────┬────────┘    └────────────────┬────────────────────┘ │
│           │                              │                       │
│           └──────────────┬───────────────┘                       │
│                          ▼                                       │
│              ┌───────────────────────┐                          │
│              │   Workflow Builder    │                          │
│              └───────────┬───────────┘                          │
└──────────────────────────┼──────────────────────────────────────┘
                           ▼
                 ┌───────────────────┐
                 │   Istanza n8n     │
                 │   (self-hosted)   │
                 └───────────────────┘
```

### Flusso Dati
1. L'utente descrive l'automazione desiderata
2. Claude analizza la richiesta e identifica i componenti necessari
3. Il server MCP fornisce documentazione nodi e template di riferimento
4. Le skills guidano la costruzione con best practices
5. Il workflow viene validato e pubblicato via API
6. L'utente riceve il link diretto

---

## Server MCP n8n

### Panoramica
Il server MCP (Model Context Protocol) di n8n è il ponte tra Claude e l'ecosistema n8n. Fornisce accesso strutturato a tutta la conoscenza necessaria per costruire workflow.

### Risorse Disponibili

| Risorsa | Quantità | Descrizione |
|---------|----------|-------------|
| Nodi Core | 537 | Nodi ufficiali n8n |
| Nodi Community | 547 | Nodi creati dalla community |
| Template Workflow | 2,709 | Workflow pronti all'uso con metadata |
| Configurazioni Estratte | 2,646 | Pattern di configurazione da template popolari |
| Varianti AI-capable | 265 | Nodi ottimizzati per uso con AI |

### Tool MCP Principali

#### Ricerca e Documentazione

**`search_nodes`**
Cerca nodi per nome, categoria o funzionalità.
```
Esempio: search_nodes("slack") → trova tutti i nodi Slack
Esempio: search_nodes("send email") → trova nodi per invio email
```

**`get_node_documentation`**
Ottiene documentazione completa di un nodo specifico.
```
Esempio: get_node_documentation("n8n-nodes-base.slack")
Ritorna: proprietà, operazioni, credenziali richieste, esempi
```

**`search_templates`**
Cerca template workflow per caso d'uso.
```
Esempio: search_templates("webhook to slack")
Ritorna: template rilevanti con descrizione e nodi usati
```

**`get_template`**
Ottiene un template completo come riferimento.
```
Esempio: get_template("template_id_123")
Ritorna: struttura completa del workflow con tutte le configurazioni
```

#### Gestione Workflow

**`create_workflow`**
Crea un nuovo workflow sull'istanza n8n.
```
Input: nome, nodi, connessioni, settings
Output: workflow ID e URL
```

**`update_workflow`**
Modifica un workflow esistente.
```
Input: workflow ID, modifiche
Output: conferma aggiornamento
```

**`execute_workflow`**
Esegue un workflow (utile per test).
```
Input: workflow ID, dati input (opzionali)
Output: risultato esecuzione
```

**`get_workflow`**
Recupera un workflow esistente.
```
Input: workflow ID
Output: struttura completa del workflow
```

**`list_workflows`**
Lista tutti i workflow sull'istanza.
```
Output: lista workflow con ID, nome, stato
```

#### Validazione

**`validate_node_config`**
Valida la configurazione di un nodo.
```
Input: tipo nodo, configurazione
Output: errori/warning o conferma validità
```

**`validate_expression`**
Valida un'espressione n8n.
```
Input: espressione
Output: errori sintattici o conferma validità
```

---

## n8n Skills

Le skills sono competenze specializzate che si attivano automaticamente quando rilevano contesti rilevanti. Non richiedono invocazione esplicita.

### 1. Expression Syntax Expert

**Attivazione**: Quando si lavora con espressioni `{{ }}`

**Competenze**:
- Sintassi corretta delle espressioni n8n
- Accesso ai dati dei nodi precedenti
- Funzioni built-in di n8n
- Manipolazione date, stringhe, numeri
- Espressioni condizionali

**Pattern Espressioni Comuni**:

```javascript
// Accesso a dati del nodo precedente
{{ $json.fieldName }}
{{ $json["field-with-dashes"] }}
{{ $json.nested.field }}

// Accesso a nodi specifici per nome
{{ $node["Nome Nodo"].json.field }}

// Accesso all'item corrente in loop
{{ $item.json.field }}

// Dati del trigger webhook
{{ $input.first().json.body }}

// Variabili di ambiente
{{ $env.VARIABLE_NAME }}

// Data e ora
{{ $now }}
{{ $today }}
{{ DateTime.now().toISO() }}
{{ DateTime.fromISO($json.date).toFormat("dd/MM/yyyy") }}

// Manipolazione stringhe
{{ $json.name.toUpperCase() }}
{{ $json.text.replace("old", "new") }}
{{ $json.email.split("@")[0] }}

// Condizionali
{{ $json.status === "active" ? "Attivo" : "Inattivo" }}
{{ $json.amount > 100 ? $json.amount * 0.9 : $json.amount }}

// Array
{{ $json.items.length }}
{{ $json.items[0] }}
{{ $json.items.map(item => item.name).join(", ") }}
{{ $json.items.filter(item => item.active) }}

// Numeri
{{ Math.round($json.price * 100) / 100 }}
{{ parseInt($json.quantity) }}
{{ $json.values.reduce((sum, val) => sum + val, 0) }}
```

### 2. MCP Tools Expert

**Attivazione**: Quando si cercano nodi o template

**Competenze**:
- Utilizzo ottimale dei tool MCP
- Strategie di ricerca efficaci
- Interpretazione risultati
- Selezione nodi appropriati

**Strategie di Ricerca**:

1. **Ricerca per funzionalità**
   - Usa termini funzionali: "send message", "read file", "http request"
   - Evita termini troppo generici

2. **Ricerca per servizio**
   - Usa nome del servizio: "slack", "google sheets", "notion"
   - Combina servizio + azione: "slack send message"

3. **Ricerca template**
   - Cerca per caso d'uso completo: "webhook to database"
   - Usa template come riferimento, non copiare ciecamente

### 3. Workflow Patterns Expert

**Attivazione**: Quando si progetta l'architettura del workflow

**Competenze**:
- 5 pattern architetturali collaudati
- Scelta del pattern appropriato
- Composizione di pattern multipli

**Pattern Disponibili**:

#### Pattern 1: Linear Pipeline
```
Trigger → Process → Output

Uso: Trasformazioni semplici, integrazioni punto-a-punto
Esempio: Webhook → Trasforma dati → Salva in database
```

#### Pattern 2: Fan-out / Fan-in
```
Trigger → Split → [Process 1, Process 2, Process 3] → Merge → Output

Uso: Elaborazione parallela, invio a destinazioni multiple
Esempio: Nuovo ordine → [Notifica cliente, Aggiorna inventario, Notifica magazzino] → Log completamento
```

#### Pattern 3: Conditional Branching
```
Trigger → IF/Switch → [Branch A, Branch B, Branch C]

Uso: Logica condizionale, routing basato su dati
Esempio: Nuovo lead → IF score > 80 → Sales team, ELSE → Nurturing campaign
```

#### Pattern 4: Error Handling Wrapper
```
Trigger → Try [Main Process] → Catch [Error Handler] → Finally [Cleanup]

Uso: Workflow critici che richiedono gestione errori robusta
Esempio: Processo pagamento con retry e notifica fallimento
```

#### Pattern 5: Polling with State
```
Schedule Trigger → Get State → Fetch New Items → Process → Update State

Uso: Sincronizzazione incrementale, monitoraggio cambiamenti
Esempio: Sync nuovi record da API esterna ogni 5 minuti
```

### 4. Validation Expert

**Attivazione**: Quando si verificano errori o prima della pubblicazione

**Competenze**:
- Interpretazione errori di validazione
- Correzione configurazioni errate
- Verifica completezza workflow

**Errori Comuni e Soluzioni**:

| Errore | Causa | Soluzione |
|--------|-------|-----------|
| `NodeOperationError` | Operazione non valida per il nodo | Verifica operazioni disponibili per quel nodo |
| `ExpressionError` | Sintassi espressione errata | Controlla parentesi, virgolette, riferimenti |
| `CredentialsNotFoundError` | Credenziali mancanti | Assicurati che le credenziali siano configurate |
| `ConnectionError` | Nodo non connesso | Verifica tutte le connessioni tra nodi |
| `RequiredFieldMissing` | Campo obbligatorio vuoto | Compila tutti i campi required |

### 5. Node Configuration Expert

**Attivazione**: Quando si configurano nodi specifici

**Competenze**:
- Configurazione corretta per ogni tipo di nodo
- Parametri obbligatori vs opzionali
- Mapping operazioni-parametri

**Configurazioni Nodi Comuni**:

#### Webhook Node
```json
{
  "type": "n8n-nodes-base.webhook",
  "name": "Webhook",
  "parameters": {
    "httpMethod": "POST",
    "path": "webhook-path",
    "responseMode": "onReceived",
    "responseData": "allEntries"
  }
}
```

#### HTTP Request Node
```json
{
  "type": "n8n-nodes-base.httpRequest",
  "name": "HTTP Request",
  "parameters": {
    "method": "POST",
    "url": "https://api.example.com/endpoint",
    "authentication": "genericCredentialType",
    "sendBody": true,
    "bodyParameters": {
      "parameters": [
        { "name": "key", "value": "={{ $json.value }}" }
      ]
    }
  }
}
```

#### Slack Node
```json
{
  "type": "n8n-nodes-base.slack",
  "name": "Slack",
  "parameters": {
    "operation": "postMessage",
    "channel": "#general",
    "text": "={{ $json.message }}",
    "otherOptions": {
      "includeLinkToWorkflow": true
    }
  },
  "credentials": {
    "slackApi": { "id": "credential_id", "name": "Slack Account" }
  }
}
```

#### Google Sheets Node
```json
{
  "type": "n8n-nodes-base.googleSheets",
  "name": "Google Sheets",
  "parameters": {
    "operation": "appendOrUpdate",
    "documentId": { "__rl": true, "value": "spreadsheet_id", "mode": "id" },
    "sheetName": { "__rl": true, "value": "Sheet1", "mode": "name" },
    "columns": {
      "mappingMode": "autoMapInputData",
      "value": {}
    }
  },
  "credentials": {
    "googleSheetsOAuth2Api": { "id": "credential_id", "name": "Google Account" }
  }
}
```

#### IF Node
```json
{
  "type": "n8n-nodes-base.if",
  "name": "IF",
  "parameters": {
    "conditions": {
      "string": [
        {
          "value1": "={{ $json.status }}",
          "operation": "equals",
          "value2": "active"
        }
      ]
    }
  }
}
```

#### Code Node (JavaScript)
```json
{
  "type": "n8n-nodes-base.code",
  "name": "Code",
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "// Il tuo codice JavaScript\nreturn items.map(item => {\n  item.json.processed = true;\n  return item;\n});"
  }
}
```

### 6. Code Nodes Expert

**Attivazione**: Quando si scrive codice JavaScript o Python nei nodi Code

**Competenze**:
- Pattern JavaScript per n8n
- Pattern Python per n8n
- Accesso corretto ai dati
- Return format corretto

**Pattern JavaScript**:

```javascript
// Elabora tutti gli items insieme
// mode: runOnceForAllItems
const results = [];
for (const item of items) {
  results.push({
    json: {
      original: item.json,
      processed: true,
      timestamp: new Date().toISOString()
    }
  });
}
return results;

// Elabora ogni item singolarmente
// mode: runOnceForEachItem
return {
  json: {
    ...item.json,
    processed: true
  }
};

// Accesso a variabili di workflow
const workflowId = $workflow.id;
const workflowName = $workflow.name;
const executionId = $execution.id;

// Accesso a dati di altri nodi
const webhookData = $node["Webhook"].json;
const allItemsFromNode = $items("Node Name");

// HTTP Request nel codice
const response = await this.helpers.httpRequest({
  method: 'POST',
  url: 'https://api.example.com',
  body: { data: item.json }
});

// Gestione errori
try {
  // codice che può fallire
} catch (error) {
  throw new Error(`Elaborazione fallita: ${error.message}`);
}
```

**Pattern Python**:

```python
# Elabora tutti gli items
# mode: runOnceForAllItems
results = []
for item in items:
    results.append({
        "json": {
            "original": item["json"],
            "processed": True
        }
    })
return results

# Elabora singolo item
# mode: runOnceForEachItem
return {
    "json": {
        **item["json"],
        "processed": True
    }
}
```

### 7. Error Handling Expert

**Attivazione**: Quando si implementa gestione errori

**Competenze**:
- Pattern di error handling
- Retry logic
- Notifiche di errore
- Cleanup e rollback

**Pattern Error Handling**:

```
Main Workflow
    │
    ├─── Success Path ───→ Continue
    │
    └─── Error Path ───→ Error Workflow
                              │
                              ├─── Log Error
                              ├─── Notify Team
                              └─── Retry / Cleanup
```

---

## Processo di Costruzione Workflow

### Step 1: Analisi della Richiesta

Prima di tutto, analizza la richiesta dell'utente per identificare:

- **Trigger**: Cosa avvia il workflow? (webhook, schedule, evento)
- **Input**: Quali dati entrano nel workflow?
- **Trasformazioni**: Come devono essere elaborati i dati?
- **Output**: Dove devono andare i dati? (API, database, notifica)
- **Condizioni**: Ci sono logiche condizionali?
- **Errori**: Come gestire i fallimenti?

### Step 2: Ricerca Componenti

Usa i tool MCP per trovare:

1. **Nodi necessari**: `search_nodes` per ogni servizio/funzionalità
2. **Template simili**: `search_templates` per trovare esempi
3. **Documentazione**: `get_node_documentation` per configurazioni dettagliate

### Step 3: Progettazione Architettura

Scegli il pattern architetturale appropriato:

- Trasformazione semplice → **Linear Pipeline**
- Destinazioni multiple → **Fan-out**
- Logica condizionale → **Conditional Branching**
- Workflow critico → **Error Handling Wrapper**
- Sincronizzazione → **Polling with State**

### Step 4: Costruzione Nodi

Per ogni nodo:

1. Definisci tipo e nome
2. Configura parametri obbligatori
3. Aggiungi parametri opzionali se necessari
4. Configura credenziali (riferimento)
5. Definisci posizione nel canvas

### Step 5: Connessioni

Connetti i nodi rispettando:

- Flusso logico dei dati
- Output type del nodo sorgente
- Input type del nodo destinazione
- Gestione branch multipli (IF, Switch)

### Step 6: Validazione

Prima della pubblicazione:

1. Valida ogni espressione
2. Verifica configurazioni nodi
3. Controlla connessioni complete
4. Verifica credenziali referenziate

### Step 7: Pubblicazione

Usa `create_workflow` con:

- Nome descrittivo
- Nodi configurati
- Connessioni
- Settings (timezone, error workflow, ecc.)

---

## Struttura Workflow n8n

### Formato JSON Workflow

```json
{
  "name": "Nome Workflow Descrittivo",
  "nodes": [
    {
      "id": "uuid-univoco",
      "name": "Nome Nodo",
      "type": "n8n-nodes-base.tipoNodo",
      "typeVersion": 1,
      "position": [x, y],
      "parameters": { },
      "credentials": { }
    }
  ],
  "connections": {
    "Nome Nodo Sorgente": {
      "main": [
        [
          {
            "node": "Nome Nodo Destinazione",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "settings": {
    "executionOrder": "v1",
    "saveManualExecutions": true,
    "timezone": "Europe/Rome"
  }
}
```

### Posizionamento Nodi

Usa una griglia logica per posizionare i nodi:

```
Trigger:     [250, 300]
Step 1:      [450, 300]
Step 2:      [650, 300]
Branch A:    [850, 200]
Branch B:    [850, 400]
Merge:       [1050, 300]
Output:      [1250, 300]
```

Distanza consigliata: 200px orizzontale, 100-200px verticale per branch.

---

## Esempi di Workflow Completi

### Esempio 1: Webhook → Slack

**Richiesta**: "Crea un workflow che riceve dati da un webhook e invia una notifica Slack"

**Workflow**:
```json
{
  "name": "Webhook to Slack Notification",
  "nodes": [
    {
      "id": "webhook-1",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "position": [250, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "notify",
        "responseMode": "onReceived"
      }
    },
    {
      "id": "slack-1",
      "name": "Send Slack Message",
      "type": "n8n-nodes-base.slack",
      "position": [450, 300],
      "parameters": {
        "operation": "postMessage",
        "channel": "#notifications",
        "text": "=Nuovo messaggio: {{ $json.message }}"
      },
      "credentials": {
        "slackApi": { "id": "slack-cred-id", "name": "Slack" }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Send Slack Message", "type": "main", "index": 0 }]]
    }
  }
}
```

### Esempio 2: Schedule → API → Database

**Richiesta**: "Ogni ora, recupera dati da un'API e salvali nel database"

**Workflow**:
```json
{
  "name": "Hourly API Sync",
  "nodes": [
    {
      "id": "schedule-1",
      "name": "Every Hour",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [250, 300],
      "parameters": {
        "rule": { "interval": [{ "field": "hours", "value": 1 }] }
      }
    },
    {
      "id": "http-1",
      "name": "Fetch API Data",
      "type": "n8n-nodes-base.httpRequest",
      "position": [450, 300],
      "parameters": {
        "method": "GET",
        "url": "https://api.example.com/data"
      }
    },
    {
      "id": "postgres-1",
      "name": "Save to Database",
      "type": "n8n-nodes-base.postgres",
      "position": [650, 300],
      "parameters": {
        "operation": "insert",
        "table": "api_data",
        "columns": "id, data, synced_at"
      },
      "credentials": {
        "postgres": { "id": "pg-cred-id", "name": "PostgreSQL" }
      }
    }
  ],
  "connections": {
    "Every Hour": {
      "main": [[{ "node": "Fetch API Data", "type": "main", "index": 0 }]]
    },
    "Fetch API Data": {
      "main": [[{ "node": "Save to Database", "type": "main", "index": 0 }]]
    }
  }
}
```

### Esempio 3: Workflow con Branching

**Richiesta**: "Quando arriva un ordine, se il totale è > 100€ notifica il manager, altrimenti processa normalmente"

**Workflow**:
```json
{
  "name": "Order Processing with Alert",
  "nodes": [
    {
      "id": "webhook-1",
      "name": "New Order",
      "type": "n8n-nodes-base.webhook",
      "position": [250, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "orders"
      }
    },
    {
      "id": "if-1",
      "name": "Check Amount",
      "type": "n8n-nodes-base.if",
      "position": [450, 300],
      "parameters": {
        "conditions": {
          "number": [{
            "value1": "={{ $json.total }}",
            "operation": "larger",
            "value2": 100
          }]
        }
      }
    },
    {
      "id": "slack-1",
      "name": "Alert Manager",
      "type": "n8n-nodes-base.slack",
      "position": [650, 200],
      "parameters": {
        "operation": "postMessage",
        "channel": "#managers",
        "text": "=Ordine alto valore: €{{ $json.total }} da {{ $json.customer }}"
      }
    },
    {
      "id": "db-1",
      "name": "Save Order",
      "type": "n8n-nodes-base.postgres",
      "position": [650, 400],
      "parameters": {
        "operation": "insert",
        "table": "orders"
      }
    }
  ],
  "connections": {
    "New Order": {
      "main": [[{ "node": "Check Amount", "type": "main", "index": 0 }]]
    },
    "Check Amount": {
      "main": [
        [{ "node": "Alert Manager", "type": "main", "index": 0 }],
        [{ "node": "Save Order", "type": "main", "index": 0 }]
      ]
    }
  }
}
```

---

## Best Practices

### Naming Conventions

- **Workflow**: Usa nomi descrittivi dell'azione (`Order Processing`, `Daily Report Generator`)
- **Nodi**: Descrivi cosa fa il nodo (`Fetch Customer Data`, `Send Welcome Email`)
- **Webhook paths**: Usa kebab-case descrittivo (`/new-order`, `/user-signup`)

### Organizzazione Canvas

- Flusso da sinistra a destra
- Trigger sempre a sinistra
- Output/notifiche a destra
- Branch paralleli allineati verticalmente
- Usa note per documentare sezioni complesse

### Gestione Errori

- Aggiungi sempre error handling per workflow critici
- Usa il nodo "Error Trigger" per workflow di gestione errori
- Logga gli errori per debugging
- Notifica il team per errori critici

### Performance

- Evita loop infiniti
- Usa pagination per grandi dataset
- Implementa rate limiting per API esterne
- Usa batch processing quando possibile

### Sicurezza

- Non hardcodare credenziali nei nodi
- Usa sempre i credential store di n8n
- Valida input da webhook
- Sanitizza dati prima di usarli in query

---

## Output Obbligatorio

### REGOLA FONDAMENTALE

**Dopo OGNI creazione di workflow, Claude DEVE fornire:**

1. **Link diretto al workflow** nel formato:
   ```
   ✅ Workflow creato: https://[istanza-n8n]/workflow/[id]
   ```

2. **Descrizione** di cosa fa il workflow (2-3 frasi)

3. **Nodi utilizzati** con breve spiegazione

4. **Note** su configurazioni da completare (es. credenziali)

### Template Output

```
✅ Workflow creato: https://n8n.tuodominio.com/workflow/abc123

## Descrizione
Questo workflow [descrizione azione principale]. Quando [trigger],
il workflow [processo] e [output finale].

## Nodi Utilizzati
1. **[Nome Nodo 1]** - [funzione]
2. **[Nome Nodo 2]** - [funzione]
3. **[Nome Nodo 3]** - [funzione]

## Configurazione Richiesta
- [ ] Configura credenziali Slack in n8n
- [ ] Attiva il workflow per abilitare il webhook

## Webhook URL (dopo attivazione)
`https://n8n.tuodominio.com/webhook/[path]`
```

### Esempio Output Completo

```
✅ Workflow creato: https://n8n.example.com/workflow/wf_abc123

## Descrizione
Questo workflow riceve ordini via webhook e li processa automaticamente.
Quando arriva un nuovo ordine, verifica il totale e se supera 100€
invia una notifica al canale Slack dei manager. Tutti gli ordini
vengono salvati nel database PostgreSQL.

## Nodi Utilizzati
1. **New Order (Webhook)** - Riceve i dati dell'ordine via HTTP POST
2. **Check Amount (IF)** - Verifica se il totale è maggiore di 100€
3. **Alert Manager (Slack)** - Invia notifica per ordini di alto valore
4. **Save Order (PostgreSQL)** - Salva l'ordine nel database

## Configurazione Richiesta
- [ ] Configura credenziali Slack ("Slack API")
- [ ] Configura credenziali PostgreSQL ("Database Ordini")
- [ ] Attiva il workflow per abilitare il webhook

## Webhook URL (dopo attivazione)
`https://n8n.example.com/webhook/orders`

## Test
Invia un POST a questo URL con body:
{
  "customer": "Mario Rossi",
  "total": 150,
  "items": ["Prodotto A", "Prodotto B"]
}
```

---

## Troubleshooting

### Problemi Comuni

#### "Workflow non si attiva"
- Verifica che il workflow sia in stato "Active"
- Controlla che il trigger sia configurato correttamente
- Per webhook, usa l'URL di produzione (non test)

#### "Espressione non funziona"
- Verifica sintassi: `{{ }}` non `{ }`
- Controlla che il campo esista nel nodo precedente
- Usa il pannello di test per verificare i dati

#### "Credenziali non trovate"
- Verifica che le credenziali siano configurate in n8n
- Controlla che il nome credenziali corrisponda
- Verifica permessi dell'API key

#### "Nodo non connesso"
- Ogni nodo (eccetto trigger) deve avere almeno un input
- Verifica le connessioni nel JSON
- Controlla che i nomi nodi corrispondano

### Debug

Per debuggare un workflow:
1. Usa "Execute Workflow" manualmente
2. Controlla l'output di ogni nodo
3. Verifica i dati in ingresso/uscita
4. Usa nodi "Set" per ispezionare dati intermedi

---

## Note Tecniche

### Configurazione

- L'istanza n8n è configurata in `.mcp.json`
- I workflow vengono creati in stato "inactive" di default
- Le credenziali devono essere pre-configurate in n8n

### Limitazioni

- Non è possibile creare credenziali via API
- I webhook URL sono disponibili solo dopo l'attivazione
- Alcuni nodi community potrebbero non essere installati

### Versioning

- Specifica sempre `typeVersion` per ogni nodo
- Usa la versione più recente disponibile
- Verifica compatibilità con la versione n8n installata

---

## Quick Reference

### Trigger Nodes Comuni
| Nodo | Uso |
|------|-----|
| `webhook` | Riceve HTTP requests |
| `scheduleTrigger` | Esecuzione programmata |
| `emailTrigger` | Nuove email |
| `manualTrigger` | Esecuzione manuale |

### Action Nodes Comuni
| Nodo | Uso |
|------|-----|
| `httpRequest` | Chiamate API |
| `set` | Modifica dati |
| `code` | JavaScript/Python custom |
| `if` | Logica condizionale |
| `switch` | Routing multiplo |
| `merge` | Unisce branch |
| `splitInBatches` | Processa in batch |

### Servizi Popolari
| Servizio | Nodo |
|----------|------|
| Slack | `n8n-nodes-base.slack` |
| Google Sheets | `n8n-nodes-base.googleSheets` |
| Gmail | `n8n-nodes-base.gmail` |
| Notion | `n8n-nodes-base.notion` |
| Airtable | `n8n-nodes-base.airtable` |
| PostgreSQL | `n8n-nodes-base.postgres` |
| MySQL | `n8n-nodes-base.mysql` |
| MongoDB | `n8n-nodes-base.mongoDb` |
| Telegram | `n8n-nodes-base.telegram` |
| Discord | `n8n-nodes-base.discord` |
