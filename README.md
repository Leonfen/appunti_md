# appunti_md — Dispensa di Medicina e Tecnologie Digitali

Questa repository è la **dispensa personale di appunti** del corso di laurea in **Medicina e Tecnologie Digitali (TD)**: copre l'intero percorso di studi, dall'anno accademico **2022/2023** (primo anno) fino al completamento di tutte le materie, e viene **aggiornata in tempo reale** — le lezioni appena tenute vengono trascritte e committate settimana per settimana.

Non è un testo pronto all'uso, ma il diario di studio che cresce insieme al corso: ogni materia ha la propria cartella, ogni lezione il proprio file.

## Come è organizzata

- **Una cartella per materia**, e dove serve **una sottocartella per sezione del corso** (es. `Toracica/Cardiologia`, `Toracica/Chirurgia vascolare`, `Malattie gastroenteriche e infettive/Endocrinologia`).
- **I file delle lezioni** seguono la convenzione `Lezione N - data - argomento.md` (o semplicemente `Lezione N.md`).
- **Le slide originali** dei corsi (PDF) restano accanto agli appunti, per consultarle quando serve (es. `Toracica/Cardiologia/Lezione 5 ….pdf`).
- Alcune materie hanno una **sottocartella di rielaborazione** (`*_riscritta`), cioè gli appunti ripuliti dopo l'esame, accanto alla trascrizione "in tempo reale".

In questo momento la dispensa contiene **oltre 1.100 appunti** ripartiti tra le materie sotto.

## Mappa delle materie

### Scienze precliniche
Biochimica · Biologia cellulare · Biologia molecolare / Biomolecolare · Genetica · Istologia · Embriologia · Fisiologia (+ versione da libro) · Anatomia · Anatomia Patologica (+ libro) · Patologia Generale (+ libro, + parte 2) · Microbiologia

### Clinica
Malattie Toraciche (Cardiologia, Chirurgia cardiaca/vascolare, Apparato respiratorio, STM applicate) · Malattie gastroenteriche e infettive (Gastroenterologia, Endocrinologia, Malattie infettive, Nutrizione clinica, STM applicate) · Patologia Clinica (+ parte 2) · Metodologia Clinica · Blocchi d'esame: Nefrologia, Neurologia, Ortopedia · Oncologia e malattie del sangue · Otorino-Odontoiatria-Oculistica · Farmacologia e Igiene (+ rielaborazione)

### Tecnologie digitali e materie ingegneristiche (specifico del corso TD)
Intelligenza Artificiale e Machine Learning · Machine Learning · Data Mining · Bioinformatica · Architetture di calcolo · Basi di dati · Tecniche di programmazione · Elettronica e Sensoristica · Elettromagnetismo · Fenomeni di Trasporto · Fisica · Biomateriali · GQSS / PGSS (scienze fisiche di base) · Diritto

> L'elenco cresce: quando parte un nuovo corso, arriva la sua cartella.

## Workflow e tooling

- La repository è anche un **vault di Obsidian**: le note usano wikilink, e i plugin installati includono **Obsidian Git** (sync automatica con GitHub), **Excalidraw** (disegni e schemi), **Dataview**, **Templater**, **Table Editor**, **Better Export PDF**.
- Il **remoto è GitHub** (`Leonfen/appunti_md`): ogni sessione di studio termina con un commit delle lezioni della settimana.
- Le lezioni mancanti vengono segnalate nei messaggi di commit (es. "mancante stmanefrologia 04.12.26") e completate nella sessione successiva.

## Come visualizzare gli appunti

Gli appunti sono scritti in **Markdown** con la sintassi di **Obsidian**: wikilink `[[…]]`, embed delle immagini `![[…]]` e proprietà in frontmatter (blocchi YAML). Si leggono senza problemi anche come normali file Markdown, ma per la navigazione completa (collegamenti tra note, graf, ricerche) conviene aprirli in [Obsidian](https://obsidian.md/download) — gratuito per l'uso personale.

### Scaricare Obsidian

Per la propria piattaforma:

| Piattaforma | Da dove |
|---|---|
| **Windows, macOS, Linux** (desktop) | [obsidian.md/download](https://obsidian.md/download) — installer ufficiale |
| macOS / iOS | App Store |
| Windows | Microsoft Store |
| Linux (alternative all'installer) | PPA, Arch (`obsidian`), Snap, Flatpak, oppure APK e release su GitHub |

Dalla stessa pagina [obsidian.md/download](https://obsidian.md/download) si scarica l'installer per la propria versione del sistema.

### Clonare la repository

Da terminale:

```bash
git clone https://github.com/Leonfen/appunti_md.git
cd appunti_md
```

In alternativa, senza usare `git`: dalla pagina GitHub della repository si scarica l'archivio ZIP dal pulsante **Code → Download ZIP** e si estrae, usando poi la cartella come vault.

### Aprire il vault in Obsidian

1. Avvia Obsidian e scegli **Open folder as vault** (*Apri una cartella esistente come vault*);
2. Seleziona la cartella appena clonata o estratta (`appunti_md`) — **la radice del vault è la radice della repository**;
3. Al primo avvio Obsidian crea la cartella `.obsidian/` con la propria configurazione (un clone fresco non la include, perché è ignorata dai `.gitignore`).

### Navigare nella dispensa

- **Una cartella alla radice = una materia**; le lezioni sono i file `Lezione N - DD.MM.YY - argomento.md`, con le slide PDF accanto.
- I **wikilink** `[[…]]` collegano le note tra loro: in Obsidian si cliccano per seguirli (funzione core, non servono plugin).
- Il **quick switcher** (`Ctrl/Cmd + O`) apre qualsiasi nota per nome; la **Graph view** (icona in alto a sinistra) mostra le connessioni tra le note.
- Le **note indice** ("Dispensa di …") raccolgono i link alle singole sezioni di una materia.

> **Nota: le immagini e i plugin non sono nel repository.** Le **immagini** (embed `![[…]]`) e la **configurazione** dell'autore (la cartella `.obsidian/` con plugin Excalidraw, Dataview, Obsidian Git, ecc.) **non fanno parte del repository**: sono ignorate dai `.gitignore`. In un clone fresco i link alle immagini restano quindi "non risolti", ma il testo degli appunti è completo; per l'esperienza completa quei file vanno tenuti sul proprio ambiente locale.

### Alternativa senza Obsidian

Per chi non vuole installare nulla, i file `.md` si leggono come testo normale:

- direttamente su **GitHub** (web): ogni file viene renderizzato come Markdown (i wikilink `[[…]]` restano però come testo grezzo);
- o in **qualsiasi editor** (VS Code, Typora, Notepad++, …) aprendo la cartella clonata.

## Cosa aspettarsi

La dispensa **cresce settimana per settimana**: le materie già ultimate restano come riferimento, quelle in corso ricevono le lezioni man mano che vengono tenute, e occasionalmente una lezione resta segnalata "mancante" finché non viene recuperata. L'obiettivo è che, a fine corso, questa repository contenga tutto il materiale di studio dell'intero percorso di Medicina e Tecnologie Digitali.
