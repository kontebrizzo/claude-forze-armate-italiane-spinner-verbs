# 🪖 Claude Code Spinner Verbs — Forze Armate Italiane Edition

Ogni progetto è una guerra. Ogni ticket è una battaglia. Ogni bug è il nemico che si annida nelle trincee del codice legacy, e tu — sviluppatore — sei l'unico che può stanarlo.

Mentre Claude Code lavora al tuo fianco, di solito vedi scorrere parole generiche: `Thinking...`, `Working...`, `Processing...`. Roba da civili. Da retrovia. Con questo pacchetto le sostituisci con dispacci operativi delle Forze Armate Italiane, perché chi combatte in prima linea sul terminale merita comunicazioni all'altezza della situazione.

```
La portaerei Cavour ha armato i missili...
Col Moschin in avvicinamento silenzioso...
Sottomarino Scirè in agguato...
Il Ministero della Difesa ha dichiarato lo stato di guerra...
```

80+ frasi basate su reparti reali, mezzi e operazioni delle Forze Armate Italiane. Perché ogni `await` è una missione, e ogni risposta dell'LLM è una vittoria guadagnata sul campo.

---

## Requisiti

- Claude Code **2.1.23 o superiore** — verifica con `claude --version`. Se sei sotto quella versione, aggiorna: un soldato con equipaggiamento obsoleto è un soldato in svantaggio tattico.

---

## Installazione

Il teatro operativo è pronto. Hai due strade per schierare le forze. La **prima** è più semplice, la **seconda** è più pulita. Entrambe portano alla vittoria.

---

### Strada 1 — Incolla direttamente in `settings.json`

Attacco frontale, nessuna sottigliezza. Entri, pianti la bandiera, esci. Apri il file di configurazione di Claude Code:

**macOS / Linux**
```bash
open ~/.claude/settings.json       # macOS
nano ~/.claude/settings.json       # Linux
```

**Windows (PowerShell)**
```powershell
notepad "$env:USERPROFILE\.claude\settings.json"
```

Se il file non esiste ancora, crealo — la logistica prima di tutto, senza rifornimenti non si avanza:

```powershell
New-Item -Path "$env:USERPROFILE\.claude\settings.json" -ItemType File -Force
```

Poi incolla questo contenuto (o aggiungilo se il file ha già altre chiavi). Queste tre frasi sono solo l'avanguardia — l'esercito completo è nel repo, pronto a essere schierato:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": [
      "La portaerei Cavour ha armato i missili",
      "Col Moschin in avvicinamento silenzioso",
      "COMSUBIN ha ricevuto l'ordine di immersione"
    ]
  }
}
```

Sostituisci l'array `verbs` con il contenuto completo di `spinner-verbs.json` che trovi in questo repo.

Riavvia Claude Code. Dispaccio ricevuto, operazione completata. Soldato operativo.

---

### Strada 2 — File separato (consigliata)

La mossa da ufficiale di stato maggiore: tieni gli spinner in un file dedicato e dici a Claude Code di caricarlo ad ogni avvio. Separazione delle responsabilità, proprio come il COVI coordina le operazioni senza scendere in trincea di persona.

**Step 1 — Copia il file nella cartella di Claude Code**

macOS / Linux:
```bash
cp spinner-verbs.json ~/.claude/spinner-verbs.json
```

Windows (PowerShell):
```powershell
Copy-Item "spinner-verbs.json" "$env:USERPROFILE\.claude\spinner-verbs.json"
```

**Step 2 — Configura il tuo terminale per caricare il file ad ogni avvio**

macOS / Linux — aggiungi al tuo `~/.zshrc` o `~/.bashrc`:
```bash
alias claude='claude --settings ~/.claude/spinner-verbs.json'
```
Poi ricarica: `source ~/.zshrc`

Windows (PowerShell) — aggiungi al tuo profilo. Prima crea il file di profilo se non esiste, poi arruola la funzione nei ranghi permanenti:
```powershell
New-Item -Path $PROFILE -ItemType File -Force

Add-Content $PROFILE "`nfunction claude { claude.exe --settings `"$env:USERPROFILE\.claude\spinner-verbs.json`" @args }"
```
Riapri PowerShell. Da quel momento `claude` caricherà automaticamente gli spinner ad ogni sessione — nessuna azione manuale richiesta, proprio come deve essere in un esercito ben addestrato.

---

### Solo per un progetto specifico

Ogni guerra ha i suoi fronti. Se vuoi gli spinner attivi solo in una cartella di progetto senza toccare la configurazione globale, puoi localizzare l'operazione — impatto chirurgico, zero danni collaterali:

```bash
cp spinner-verbs.json <cartella-progetto>/.claude/settings.local.json
```

Claude Code applica automaticamente `settings.local.json` quando viene lanciato da quella cartella. Il file è già nel `.gitignore` di default, quindi non finirà mai in commit. Niente fughe di notizie verso il repository nemico.

---

## Glossario dei reparti

Ogni soldato conosce i propri commilitoni. Per chi non frequenta i bollettini del Ministero della Difesa e non sa distinguere un Col Moschin da un Carabiniere in borghese — consideralo il briefing pre-missione:

| Reparto / Mezzo | Chi sono |
|---|---|
| **Col Moschin** | 9° Reggimento d'Assalto Paracadutisti — le forze speciali dell'Esercito, tra le più antiche d'Europa |
| **COMSUBIN** | Comando Subacquei e Incursori della Marina Militare — forze speciali anfibie e subacquee |
| **GIS** | Gruppo di Intervento Speciale dei Carabinieri — antiterrorismo d'élite |
| **NOCS** | Nucleo Operativo Centrale di Sicurezza della Polizia di Stato |
| **17° Stormo Incursori** | Forze speciali dell'Aeronautica Militare, specializzati in HALO/HAHO |
| **Reggimento Tuscania** | Reggimento Paracadutisti dell'Arma dei Carabinieri |
| **Battaglione San Marco** | Fanteria di Marina — operazioni anfibie |
| **Reggimento Lagunari "Serenissima"** | Unico reparto lagunare dell'Esercito, erede della tradizione veneziana |
| **Brigata "Folgore"** | La più famosa brigata aviotrasportata italiana, leggendaria dall'El Alamein |
| **Brigata Alpina "Taurinense"** | Brigata alpina storica, operativa sulle Alpi occidentali |
| **Brigata Alpina "Julia"** | Brigata alpina del Nord-Est, veterana di numerose missioni internazionali |
| **Brigata "Ariete"** | Principale brigata corazzata dell'Esercito |
| **Brigata "Granatieri di Sardegna"** | La brigata più antica dell'Esercito Italiano |
| **Fregate FREMM** | Le più moderne fregate della Marina: Bergamini, Fasan, Margottini, Carabiniere, Alpino, Rizzo, Martinengo |
| **Portaerei Cavour** | Portaerei ammiraglia della Marina Militare |
| **Nave Garibaldi** | Portaerei leggera della Marina Militare |
| **Sottomarino Scirè** | U212A, intitolato all'eroe Junio Valerio Borghese |
| **Sottomarino Todaro** | U212A, intitolato a Salvatore Todaro, comandante leggendario della II GM |
| **F-35** | Caccia multiruolo di 5ª generazione, operativi da Amendola e Ghedi |
| **Eurofighter Typhoon** | Caccia multiruolo, spina dorsale della difesa aerea italiana |
| **Tornado IDS** | Bombardiere da interdizione dell'Aeronautica Militare |
| **AW-129 Mangusta** | Elicottero d'attacco dell'Esercito |
| **COSMO-SkyMed** | Costellazione di satelliti militari/duali per osservazione della Terra |
| **SAMP/T** | Sistema missilistico terra-aria a lungo raggio (ASTER 30) |
| **COFS** | Comando Operativo delle Forze Speciali — coordina tutte le FS interforze |
| **COVI** | Comando Operativo di Vertice Interforze — il vertice operativo nazionale |
| **ROS** | Raggruppamento Operativo Speciale dei Carabinieri |
| **Reggimento Savoia Cavalleria** | Il più antico reggimento di cavalleria dell'Esercito |
| **Reggimento Genio Guastatori** | Specialisti in breaching, demolizioni e ostacoli |

---

## Aggiungere frasi

Nessun esercito smette di crescere. Apri `spinner-verbs.json`, aggiungi stringhe all'array `verbs`, riavvia Claude Code. Rinforzi sempre benvenuti — ogni nuovo reparto schierato è una battaglia in più che possiamo vincere.

Criteri consigliati: reparti e mezzi reali e verificabili, frasi sotto le 7 parole, gerundio o dichiarativo breve. Le autocelebrazioni tipo "Sto vincendo la guerra" non passano la selezione — ci vuole disciplina militare. Vedi [CONTRIBUTING.md](./CONTRIBUTING.md) per le linee guida complete.

---

## Troubleshooting

Anche nelle migliori operazioni ci sono imprevisti. Ecco come neutralizzarli.

**Non vedo gli spinner nuovi**
Verifica la versione: `claude --version` (richiede ≥ 2.1.23). Poi riavvia completamente Claude Code — non basta ricaricare la shell, proprio come non basta cambiarsi il cappello per essere un generale. Serve un vero cambio di guardia.

**Vedo sia i miei spinner che quelli di default**
Infiltrati nemici nelle comunicazioni. Stai usando `"mode": "append"`. Cambia in `"replace"` per sostituire completamente i default ed evitare che "Processing..." contamini i dispacci operativi.

**Caratteri accentati o speciali visualizzati male**
Il terminale non è in UTF-8 — situazione inaccettabile in teatro operativo, un soldato che non capisce gli ordini è un pericolo per tutti. Su Linux: `export LANG=it_IT.UTF-8`. Su macOS funziona di default (la Marina ringrazia). Su Windows, in PowerShell: `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`.

---

## Riferimenti

- [Claude Code — documentazione ufficiale](https://docs.claude.com/en/docs/claude-code/overview)
- [Issue GitHub originale della feature `spinnerVerbs`](https://github.com/anthropics/claude-code/issues/21599)
- [Articolo di Daniel Miessler che ha lanciato la moda dei custom spinner verbs](https://danielmiessler.com/blog/customized-spinner-verbs-in-claude-code)
- [Forze Armate Italiane — sito ufficiale](https://www.difesa.it)

---

## Licenza

MIT. Uso libero, anche in zone di conflitto. La guerra del codice non si ferma mai.

*Avanti Savoia.* 🎖️
