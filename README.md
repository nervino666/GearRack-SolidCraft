# GearRack per SolidCraft

Plug-in per **SolidCraft** che crea ingranaggi e cremagliere **parametrici**, pronti per la stampa 3D:
diritti, elicoidali e a spina di pesce, corone interne, coppie coniche, riduttori planetari, viti
senza fine, differenziali e cremagliere. Profilo a **evolvente esatto**, foro albero tondo o a D,
mozzi con grani, sedi per cuscinetti.

Autore: Nervino666 · Licenza: [Apache 2.0](LICENSE) · Per SolidCraft 0.61 o successivo, Windows.
Esiste anche la versione per Rhinoceros: [GearRack-Rhinoceros](https://github.com/Nervino666/GearRack-Rhinoceros).

![Coppia di ingranaggi diritti (schema)](immagini/gearrack-diritto.png)

| Riduttore planetario | Cremagliera e pignone |
|---|---|
| ![Schema del riduttore planetario](immagini/gearrack-planetario.png) | ![Schema di cremagliera e pignone](immagini/gearrack-cremagliera.png) |

*Le figure di questa pagina sono schemi 2D disegnati con lo stesso profilo a evolvente del plug-in,
per mostrare cosa si ottiene in ogni scheda.*

---

## Installazione

### Da GitHub, con aggiornamento online (consigliato)

1. Apri SolidCraft.
2. Vai in **Preferences › Plugins** e scegli l'installazione da **GitHub / URL**.
3. Scrivi l'indirizzo del repository:

   ```
   Nervino666/GearRack-SolidCraft
   ```

4. La schermata di conferma mostra cosa chiede il plug-in: solo comandi di modellazione e di
   misura. Il plug-in **non accede a file né alla rete** e non chiede altri permessi.
   Premi **Install**.

### Dal file .zip

1. Apri la pagina **[Releases](../../releases)** e scarica `gearrack-<versione>.zip`. Puoi
   scaricarlo anche da questa pagina. **Non estrarlo:** SolidCraft installa lo zip così com'è.
2. In SolidCraft vai in **Preferences › Plugins › Install plugin...** e scegli il file `.zip`.
3. Conferma i permessi con **Install**.

### Aggiornamento online

Dalla versione 1.2.3 l'aggiornamento lo gestisce **SolidCraft** stesso: controlla la pagina
Releases di questo progetto e, quando c'è una versione più recente, ti propone di installarla
(**Preferences › Plugins**). Non serve nessun comando del plug-in e non servono permessi.
Se il plug-in lo hai installato con una versione precedente, installa una volta la nuova
dalla pagina **Releases**: da lì in poi si aggiorna da solo.

### Disinstallare

In **Preferences › Plugins** seleziona *GearRack* e scegli **Remove**.

---

## Come si usa

Nella scheda **Model**, gruppo **GearRack**, compaiono i comandi, uno per ogni tipo di pezzo.
Ognuno apre una finestra con i suoi campi, divisi in sezioni.

1. Scegli il comando del pezzo che ti serve.
2. Imposta modulo, numero di denti e le altre misure.
3. Con la casella **Preview** il pezzo compare mentre cambi i valori. Di default l'anteprima è
   **veloce**: taglia un solo vano per ruota, per vedere misure e posizioni in pochi istanti. Spunta
   **Anteprima completa** per vedere tutti i denti.
4. Premi **Esegui**.
5. Controlla il risultato e poi esporta in **STL** o **3MF** per la stampa.

### I comandi

| Comando | Cosa crea |
|---|---|
| **Diritto** | Ingranaggio a denti diritti; anche **a gradini** (una seconda ruota sopra la prima, in un solo pezzo) e con **ruota accoppiata** in presa (campo *Denti ruota accoppiata*; interasse e fase calcolati, pezzo separato). |
| **Elicoidale** | Elica singola o **doppia a V** (spina di pesce), destra o sinistra, con l'eventuale ruota accoppiata in presa. |
| **Interno** | Corona a dentatura interna (con fondello se indichi un foro) e il pignone coniugato in presa. |
| **Conico** | Coppia conica con qualsiasi angolo tra gli assi, a denti diritti. |
| **Planetario** | Sole, pianeti, corona e portatreno con i perni, tutti in fase. I denti del sole seguono corona e pianeti: sole = corona − 2 × pianeta. |
| **Vite senza fine** | Vite (1-4 principi, destra o sinistra) e ruota elicoidale; albero integrato con foro motore a D. |
| **Differenziale** | Planetari, satelliti, perno a croce, contenitore in due metà con flangia e viti, e **corona d'ingresso** a scelta (*Tipo di corona*): **cilindrica** (diritta, elicoidale o a spina di pesce, sulla flangia), **conica** a denti diritti (anche in un solo pezzo con il contenitore) oppure **puleggia GTX** per cinghia dentata, con puleggia motore e cinghia. Con campi per le **tolleranze** (gioco tra i denti, gioco di cave e cinghia). |
| **Cremagliera** | Cremagliera semplice o doppia, con il pignone in presa. |

| Elicoidale (singola, sinistra, doppia a V) | Corona interna e pignone |
|---|---|
| ![Eliche destra, sinistra e doppia a V](immagini/gearrack-elicoidale.png) | ![Corona interna con il pignone](immagini/gearrack-interno.png) |

| Coppia conica | Vite senza fine e ruota |
|---|---|
| ![Coppia conica in sezione](immagini/gearrack-conico.png) | ![Vite senza fine e ruota](immagini/gearrack-vite.png) |

![Differenziale a ingranaggi conici in sezione](immagini/gearrack-differenziale.png)

In ogni pezzo, dove ha senso, puoi avere:

- **foro albero** tondo oppure **a D** (albero motore spianato: il "piano" è la misura dal piano
  al lato opposto);
- **mozzo** sotto o sopra la fascia, con **grani** radiali a 90 gradi;
- **cuscinetto** radiale (684, 623, 624, 695, 625, 626, 608, 6000, 6001, 6200, 6201): sedi alle due
  facce e foro passante con battuta;
- **gioco** tra i denti;
- **cerchi primitivi** come curve di riferimento.

### Stampa 3D

| Campo | Significato |
|---|---|
| Compensazione fori | Aggiunge questi mm al diametro di ogni foro (alberi, sedi dei cuscinetti, grani, viti), per compensare il restringimento della stampa. |
| Anteprima completa | Spenta, l'anteprima taglia un solo vano per ruota (veloce). Accesa, taglia tutti i vani. |

### Planetario: portatreno e distanziali

Nel gruppo **Portatreno** del comando Planetario:

| Campo | Significato |
|---|---|
| Crea il portatreno con i perni | Un disco sopra gli ingranaggi, con un perno per ogni pianeta che scende nel foro del pianeta. |
| Spessore del portatreno | Spessore del disco, in mm. |
| Distanza dai denti | Spazio tra i pianeti e il disco. |
| **Distanziali sui perni** | Aggiunge, per ogni perno, un **anello distanziale** che riempie la distanza tra la faccia dei pianeti e il disco. Sono pezzi separati (rondelle), infilati sul perno, e non toccano i denti. |
| Gioco dei perni | Gioco tra perno e foro del pianeta. |
| Foro centrale | Foro nel disco; se il mozzo del sole è sopra, si allarga da solo per lasciarlo passare. |

### Messaggi

- Gli errori che impediscono la creazione (valori impossibili) compaiono nella finestra sul campo
  da correggere.
- Gli avvisi (cuscinetto che non entra, denti sotto il minimo senza sottotaglio...) sono nel
  riepilogo del comando; i pezzi con un problema sono colorati di **rosso**.

### Limiti

- Il risultato non è parametrico nella cronologia: per cambiare misure si rilancia il comando.
- Ogni comando ha al massimo 30 secondi e 256 chiamate a SolidCraft (limiti di SolidCraft): pezzi
  con moltissimi denti larghi ed elicoidali possono superarli.
- Differenziale: la corona conica ha solo denti diritti, e la cinghia della corona GTX è liscia
  (senza denti); niente smusso di stampa. La corona conica impiega parecchio (decine di secondi):
  è normale.
- Coppia conica a spirale e a spina di pesce, e corona conica a spirale: nella versione per Rhino,
  non ancora in questa.
- La vite ha il filetto a fianchi diritti nella sezione assiale; la ruota è un'elicoidale
  cilindrica (non globoidale): va bene per la stampa 3D.

---

## Licenza

Apache License 2.0: vedi [LICENSE](LICENSE). Puoi usare, copiare, modificare e ridistribuire
GearRack, anche per scopi commerciali, mantenendo l'avviso di copyright e la licenza.
