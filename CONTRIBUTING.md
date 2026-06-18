# Contribuire 🪖

Ogni guerra ha bisogno di rinforzi. Se vuoi aggiungere frasi, correggere un nome sbagliato, o proporre un preset tematico, sei nel posto giusto: il fronte ha sempre bisogno di soldati preparati. Qui sotto trovi il briefing completo per non fare figuracce davanti allo Stato Maggiore.

---

## Come si apre una PR

Questa è la procedura operativa standard. Seguila e la missione va a buon fine.

**1. Fork e branch**

Fai un fork del repo e crea un branch con nome che dica cosa stai facendo — ogni operazione ha un nome, anche le tue:

```
aggiungi-alpini
fix-nome-fregata-martinengo
preset-marina-militare
```

Evita branch chiamati `fix`, `update`, `modifica` — non dicono niente, fanno perdere tempo a tutti e non si vince una guerra con ordini vaghi.

**2. Modifica `spinner-verbs.json`**

Apri il file, aggiungi le tue stringhe all'array `verbs`. Ogni frase è una riga, tra virgolette, separata da virgola. Niente di complicato — è JSON, non un documento classificato.

**3. Valida il JSON prima di committare**

Un JSON malformato blocca tutto il reparto. Verificalo prima di avanzare:

```bash
# macOS / Linux
jq . spinner-verbs.json

# Windows (PowerShell)
Get-Content spinner-verbs.json | ConvertFrom-Json
```

Se il comando non dà errori, sei pronto all'assalto. Se dà errori, c'è una virgola di troppo o una virgoletta che manca — leggiti il messaggio, si capisce. Un soldato controlla l'equipaggiamento prima di partire.

**4. Aggiorna il glossario se serve**

Se hai aggiunto un reparto o un mezzo che non compare già nella tabella del [README](./README.md), aggiungi una riga al glossario. Ogni commilitone deve essere presentato ai ranghi: nome e una descrizione di una-due righe bastano. Chi legge non dovrebbe dover aprire Wikipedia per capire chi sia il Battaglione San Marco.

**5. Apri la PR**

Nella descrizione scrivi cosa hai aggiunto e perché meritava di stare qui. Non serve una relazione di servizio completa — due righe vanno benissimo. La catena di comando legge tutto.

---

## Cosa accettiamo

Ogni recluta che entra nei ranghi deve soddisfare gli standard. Ecco i criteri di selezione.

**Frasi ben formate**

Il formato dello spinner è un gerundio o una frase dichiarativa breve. La battaglia si combatte con le parole giuste:

- `Acquisendo il bersaglio` — gerundio, pulito ✓
- `La Brigata Folgore è in caduta libera` — dichiarativo, cinematografico ✓
- `FUOCO A VOLONTÀ!!!` — nessun reparto serio comunica così ✗

Rimani sotto le 7 parole dove possibile. Il terminale ha spazio limitato e le frasi lunghe vengono troncate in modo inglorioso — un dispaccio tagliato a metà può cambiare l'esito di una battaglia.

Usa il sentence case: prima lettera maiuscola, tutto il resto minuscolo. `Col Moschin in avvicinamento` ✓ — `COL MOSCHIN IN AVVICINAMENTO` sembra che qualcuno abbia perso la testa sotto il fuoco ✗.

**Reparti e mezzi reali**

Solo Forze Armate Italiane: Esercito, Marina Militare, Aeronautica Militare, Arma dei Carabinieri, Guardia di Finanza in operazioni militari. Niente invenzioni, niente crossover con Top Gun. Combattiamo con truppe reali.

Usa i nomi ufficiali corretti. Il reparto si chiama "9° Reggimento d'Assalto Paracadutisti Col Moschin", non "i Navy SEAL italiani". Chi ha combattuto sul campo merita essere nominato correttamente.

**Operazioni storiche**

Le operazioni storiche de-classificate sono benvenute: Operazione Ippocampo, Operazione Leonte, Operazione Antica Babilonia, ecc. Se è di pubblico dominio e verificabile, è un rinforzo prezioso.

Le operazioni classificate non le aggiungere. Se le conosci, sai già perché non farlo. Se non le conosci, non inventarle — i dispacci falsi costano vite.

**Tono**

L'ironia è benvenuta — è metà del progetto. Il nemico non è l'esercito, è il codice. L'insulto a reparti, istituzioni o persone no. La battuta sull'esercito è approvata purché sia quella che farebbe ridere anche il Generale.

Niente umorismo politico esplicito. Lo spinner di Claude Code non è un volantino di propaganda — è equipaggiamento operativo.

---

## Proporre un preset tematico

Ogni arma ha le sue specializzazioni. Se vuoi creare un file dedicato a un ramo specifico — `spinner-verbs-alpini.json`, `spinner-verbs-marina.json`, `spinner-verbs-carabinieri.json` — apri prima una issue per allineamento. Così evitiamo che due plotoni avanzino sullo stesso obiettivo senza saperlo. Il fuoco fratricida digitale non è piacevole e non porta medaglie.

---

## Segnalare un errore

Hai trovato un nome sbagliato, un reparto inesistente, una data storica errata? Il nemico si annida nei dettagli. Apri una issue con il tag `fix` e spiega cosa c'è di sbagliato e come dovrebbe essere. Le correzioni fattuali sono le PR più benvenute di tutte — ogni errore corretto è una battaglia vinta.

---

## Domande

Nessuna domanda è stupida in fase di briefing. Apri una issue con il tag `question`. Si ragiona insieme, possibilmente senza artiglieria.

*Avanti Savoia.* 🎖️
