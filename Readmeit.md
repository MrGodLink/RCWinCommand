<p align="center">
  <img src="logo.png" alt="Logo RCWinCommand" width="128">
</p>

<h1 align="center">RCWinCommand</h1>

<p align="center">
  Lancia tutte le scorciatoie del <b>tasto Windows</b> con un solo clic.<br>
  <a href="README.md">🇬🇧 Read in English</a>
</p>

---

## Cos'è?

**RCWinCommand** è una piccola app veloce per Windows con un'interfaccia scura in stile
Windows 11. Ogni scheda è una scorciatoia `Win + <tasto>`: cliccandola, il programma
invia al sistema la combinazione di tasti, esattamente come se la premessi sulla tastiera.

È utile con touch screen e tablet, durante presentazioni o dirette, per chi ha esigenze di
accessibilità, o semplicemente per **scoprire** tutte le scorciatoie nascoste dietro il tasto Windows.

## Funzionalità

- **67 scorciatoie** divise in 6 categorie: Principali, Sistema, Finestre e desktop,
  Barra delle applicazioni, Schermo e media, Accessibilità
- **Ricerca** per nome, descrizione o tasto (es. `shift s`, `emoji`, `desktop`)
- **Filtri per categoria** e griglia di schede adattabile alla finestra
- **Ritardo** prima dell'invio (subito / 2 s / 5 s): utile per le scorciatoie che agiscono
  sulla finestra attiva, come l'aggancio con le frecce
- **Minimizza dopo il clic**: nasconde RCWinCommand, così la scorciatoia arriva alla finestra che stavi usando
- Modalità **sempre in primo piano**
- Feedback visivo a ogni clic e barra di stato
- Aspetto nativo: barra del titolo scura personalizzata, font Segoe UI, colori d'accento di Windows 11
- Un solo `.exe` portatile, senza installazione e senza servizi in background

## Scorciatoie incluse (estratto)

| Scorciatoia | Azione | Scorciatoia | Azione |
|---|---|---|---|
| `Win + S` / `Q` | Cerca | `Win + E` | Esplora file |
| `Win + R` | Esegui | `Win + D` | Mostra / nascondi desktop |
| `Win + M` | Riduci tutto a icona | `Win + L` | Blocca schermo |
| `Win + X` | Menu utente avanzato | `Win + I` | Impostazioni |
| `Win + A` | Impostazioni rapide | `Win + V` | Cronologia appunti |
| `Win + P` | Proietta | `Win + K` | Trasmetti (Cast) |
| `Win + Z` | Layout di aggancio | `Win + Shift + S` | Cattura schermo |
| `Win + Alt + R` | Registra (Game Bar) | `Win + Ctrl + D` | Nuovo desktop virtuale |

…e molte altre: aggancio finestre, desktop virtuali, app della barra `1`–`9`, lente
d'ingrandimento, Narratore, tastiera su schermo, filtri colore, HDR e così via.

## Requisiti

- Windows 10 o Windows 11, 64 bit
- Un driver grafico con OpenGL 2.0 o superiore (presente su qualsiasi PC moderno;
  può mancare in alcune macchine virtuali o sessioni remote)

## Utilizzo

1. Scarica `RCWinCommand.exe` e fai doppio clic.
2. Clicca una scheda per inviare la scorciatoia.
3. Dalla barra in basso imposti il ritardo, la minimizzazione dopo il clic o il "sempre in primo piano".
4. Il pulsante **ⓘ** nella barra del titolo apre la finestra *Informazioni*.

## Note

- Alcune scorciatoie dipendono dalla versione e dalle impostazioni di Windows. Ad esempio
  `Win + C` apre Copilot nelle versioni recenti di Windows 11, e `Win + Ctrl + C`
  (filtri colore) funziona solo se la funzione è attiva nelle Impostazioni.
- L'eseguibile **non è firmato digitalmente**: la prima volta Windows SmartScreen può
  mostrare un avviso. Scegli *Ulteriori informazioni → Esegui comunque* se ti fidi del file.
- RCWinCommand non legge la tastiera, non usa la rete e non raccoglie alcun dato:
  si limita a *inviare* la combinazione di tasti che clicchi.

## Autore

**Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

## Licenza

Rilasciato con [licenza MIT](LICENSE).
Il progetto è distribuito **solo in forma binaria**: il codice sorgente non è pubblicato.
