## 🔥 JÐWØ®LÐ ØS — TUI Repository (jdwos-tui)

Repository ufficiale dedicato esclusivamente alle Text User Interface (TUI) proprietarie nate per l'ecosistema JÐWØ®LÐ ØS (Arch Linux secondo Mr_Jack).
Ogni modulo presente in questo repository è progettato per girare in modo nativo e leggero dentro terminali moderni (ottimizzato per Kitty con motore grafico TrueColor 24-bit e hyperlink cliccabili OSC 8).

## 🧩 Cosa trovi in questo Repository

* Inferno Core 666 (jdwos-ic666): L'hub centrale delle utility di sistema da terminale (Nuke, Stream Player, Media Control).
* Local Agent AI Suite (jdwos-lais): Gestione offline e on-demand di agenti AI locali su CPU/RAM (Ollama + modelli Qwen Coder + OpenCode TUI).
* Meta-Package Selector (jdwos-meta-pkg) & Edizioni (plasma, gnome, cinnamon, junior): Selettore interattivo e profili completi per trasformare una base Arch minimale in JÐWØ®LÐ ØS.
* Ed altro ancora...

Niente database pesanti, niente rallentamenti, niente compilazioni infinite e nessun repository di terze parti da aggiungere (la logica è integrata nel core). Tutto ciò che serve come dipendenza viene prelevato direttamente dai repository ufficiali stabili di Arch Linux.

## 🚀 Istruzioni di Installazione/Rimozione e Consultazione

Non è necessario scaricare manualmente i file da questa pagina. Usa il Package Manager Unificato (**[jdwos](https://github.com/JDWorld/jdwos-pm)**):
```bash
# Elenca tutti i Pacchetti .JDW installati nel sistema
jdwos list

# Elenca tutte le TUI disponibili sul cloud con data di aggiornamento
jdwos list-cloud

# Cerca una TUI per nome, descrizione o tag
jdwos search ai

# Visualizza la scheda tecnica completa
jdwos info jdwos-lais

# Installa il modulo selezionato
sudo jdwos install jdwos-lais

# Rimozione Chirurgica della TUI selezionata
sudo jdwos remove jdwos-lais
```

(Nota: ogni tool installato con prefisso interno jdw- è invocabile direttamente tramite il comando unificato jdwos <nome_tool> e risiede isolato in /usr/share/jdworldos/jdwos-ic666/modules/).

