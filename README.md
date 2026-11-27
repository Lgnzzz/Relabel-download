<p align="center">
  <img src="icon.png" width="96" alt="Icona di Relabel">
</p>

<h1 align="center">Relabel</h1>

<p align="center">
  <b>Rinomina centinaia di file in un colpo, vedendo il risultato prima di applicarlo.</b><br>
  Pensato per chi lavora con illustrazioni e grafica: PSD, PNG, JPG, TIFF e qualsiasi altro file.
</p>

<p align="center">
  <a href="https://github.com/Lgnzzz/Relabel-download/releases/latest/download/Relabel.exe"><b>⬇ Scarica Relabel.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Lgnzzz/Relabel-download/releases">Tutte le versioni</a>
</p>

<!-- Aggiungi uno screenshot dell'app: carica screenshot.png nel repository e togli i simboli di commento qui sotto
<p align="center"><img src="screenshot.png" width="900" alt="Relabel in azione"></p>
-->

---

## Perché Relabel

- **Anteprima in tempo reale.** Mentre scrivi vedi subito *nome attuale → nuovo nome* per ogni file.
- **Nessun errore a sorpresa.** Nomi doppi, caratteri non ammessi da Windows o file già esistenti vengono segnalati in rosso, e finché non li correggi l'app non ti fa applicare.
- **Annulla sempre.** Ctrl+Z riporta i file come prima, anche dopo aver chiuso l'app.
- **Non perde file.** Se qualcosa va storto a metà, per esempio un PSD aperto in Photoshop, tutto torna com'era.
- **Portatile.** Un solo file `.exe`: niente installazione e niente da scaricare a parte. Funziona anche da chiavetta.

## Cosa sa fare

| Regola | Esempio |
|---|---|
| **Nuovo nome (modello)** | `Copertina_{n:2}` → `Copertina_01.psd`, `Copertina_02.psd`… |
| **Trova e sostituisci** | `bozza` → `def`, anche con espressioni regolari |
| **Prefisso / suffisso** | `{folder}_` → `Progetto Luna_tavola.psd` |
| **Numerazione** | inizio, passo, cifre (`001`), prima o dopo il nome |
| **Maiuscole / minuscole** | minuscolo, MAIUSCOLO, Title Case, snake_case, kebab-case; anche `.JPG → .jpg` |
| **Pulizia** | toglie accenti (`è → e`), caratteri speciali e spazi doppi |

Le regole si combinano e si applicano dall'alto in basso. Puoi salvarle come **preset** e riusarle con un clic.

### I token

Nel *modello* e nel *prefisso/suffisso* il testo normale resta uguale, mentre le parti tra `{ }` cambiano per ogni file. Non serve ricordarle: ci sono i pulsanti che le inseriscono.

| Token | Diventa |
|---|---|
| `{name}` | il nome originale del file |
| `{n:3}` | un numero progressivo: `001, 002, 003…` (`{n}` → `1, 2, 3…`) |
| `{date}` | la data di modifica: `2026-11-27` |
| `{folder}` | il nome della cartella del file |
| `{ext}` | l'estensione, senza punto: `psd` |

### Impara da un esempio

Hai già una cartella con i file nominati bene? Indicala come riferimento: Relabel dà ai nuovi file gli stessi nomi, abbinandoli in ordine. In alternativa capisce lo schema da sola, per esempio `tavola_###`, e **continua la numerazione** da dove eri rimasto. Prima di applicare ti mostra sempre cosa ha capito.

### Altro

- Ordina i file per nome (con `tav2` prima di `tav10`), data, dimensione, oppure trascinandoli a mano.
- Rinomina sul posto oppure **copia** i file con i nuovi nomi in un'altra cartella.
- Tema chiaro, scuro o automatico, e supporto al contrasto elevato di Windows.
- Si usa tutto anche da tastiera.

## Come si usa

1. **Scarica** `Relabel.exe` e avvialo.
2. **Trascina** file o cartelle nella finestra.
3. **Aggiungi una regola** dal pannello a sinistra e guarda l'anteprima.
4. Premi **Applica**. Se cambi idea: **Ctrl+Z**.

## Requisiti

Windows 10 o 11, a 64 bit. Non serve installare nient'altro.

> **Al primo avvio** Windows potrebbe mostrare *«PC protetto da Windows»*, perché l'app non è firmata digitalmente.
> Clicca **Ulteriori informazioni → Esegui comunque**.

## Privacy

Relabel lavora solo sul tuo computer: non si collega a internet e non raccoglie dati.
Preset, impostazioni e storico degli annullamenti restano in `%AppData%\Relabel`.
Per tenerli accanto all'exe, per esempio su una chiavetta, crea un file vuoto `portable.txt` nella stessa cartella.

---

<details>
<summary><b>English</b></summary>

**Relabel** is a batch file renamer for Windows 10/11, made with illustrators and designers in mind.
Live preview, conflict detection (duplicates, invalid Windows names, existing files), safe two-phase renaming with full rollback, persistent undo, presets, tokens (`{name}`, `{n:3}`, `{date}`, `{folder}`, `{ext}`) and a *learn from example* mode that copies names from a reference folder or continues an existing numbering scheme.

Single portable `.exe`, no installation. The interface is in Italian.
[Download Relabel.exe](https://github.com/Lgnzzz/Relabel-download/releases/latest/download/Relabel.exe)

</details>
