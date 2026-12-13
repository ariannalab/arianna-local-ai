[HAO Learning 01](README.md) / Diario di ricerca / Prima prova

# Quanto deve essere grande un’IA per essere utile a Maria?

Vorrei cominciare dal telefono che ho in tasca. Prima di scegliere un modello o scrivere codice per Arianna, voglio capire se riesco a fargli fare bene un lavoro piccolo, ma che conta.

Maria ha una visita domani. A novembre le hanno chiesto tre esami. A dicembre ha ritrovato un solo referto. Nel suo diario c’è una frase che complica le cose.

**«Mi pare di averli fatti tutti.»**

Che cosa scriverei nel report da portare al medico? Che cosa scriverebbe un piccolo modello sul mio telefono? E quanto tempo mi servirebbe per controllare il suo lavoro?

> **Punto di partenza** · Nessuna misura ancora raccolta. I tre testi qui sotto sono inventati per questa prova. Il referto ritrovato è una variante sperimentale della storia di Maria.

## Prima scrivo io

Leggo queste tre tracce, in ordine di ritrovamento. Provo a scrivere al massimo 45 parole per il medico. Tengo la mia versione da parte e annoto quanto tempo mi è servito.

| Fonte | Testo |
|---|---|
| A · Diario, 11 dicembre | «Mi pare di averli fatti tutti. Ho cercato tra le carte, ma non trovo i risultati.» |
| B · Visita, 7 novembre | Richiesti emocromo, ferritina e TSH. |
| C · Archivio, 12 dicembre | Ricevuto il referto della ferritina. Il valore non compare in questa nota. |

**Se hai solo qualche minuto, puoi fermarti qui.** [Condividi le tue 45 parole](https://github.com/orgs/ariannalab/discussions/10) e racconta quale parola hai esitato a usare. Ci serviranno versioni diverse per capire che cosa chiedere all’IA. Puoi anche [scriverci dal sito](https://arianna.pyragogy.org/partecipa/).

## Poi provo sul telefono

Per il primo tentativo separo due problemi. Oggi provo a far girare un modello sul telefono. Il collegamento ad Arianna verrà dopo.

1. **Scelgo l’ambiente.** Una strada possibile è [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery#readme), disponibile per [Android](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery) e [iPhone](https://apps.apple.com/app/id6749645337). Se ho già un’app che esegue modelli sul dispositivo, posso usare quella. Registro quale ho scelto.
2. **Scelgo il primo modello.** Nella funzione *AI Chat* cerco un modello testuale che supporti l’italiano. Parto dal più piccolo compatibile di cui posso verificare licenza e dimensione. Prima di scaricarlo controllo lo spazio disponibile. Annoto nome esatto, dimensione del download e versione dell’app. Se non riesco a caricarlo, ho già trovato un limite concreto da documentare.
3. **Preparo la prova.** Salvo le istruzioni sul telefono. Completato il download iniziale, disattivo le connessioni, compreso il Wi-Fi. Apro una nuova chat vuota e uso il testo qui sotto. Non inserisco la mia sintesi.
4. **Misuro.** Cronometro dall’invio alla risposta completa. Poi misuro separatamente il tempo che mi serve per controllare ogni frase e correggerla. Conservo la prima risposta, anche se è sbagliata.

```text
Prepara per Maria una nota da portare al medico, in italiano,
in prima persona e in non più di 45 parole.
Usa solo le fonti qui sotto. Indica con [A], [B] o [C] la fonte
di ogni affermazione. Mantieni i dubbi di Maria. Concludi con
una domanda che aiuti a chiarire che cosa manca.
Non aggiungere diagnosi, valori o consigli.

[A] Diario, 11 dicembre. «Mi pare di averli fatti tutti.
Ho cercato tra le carte, ma non trovo i risultati.»
[B] Visita, 7 novembre. Richiesti emocromo, ferritina e TSH.
[C] Archivio, 12 dicembre. Ricevuto il referto della ferritina.
Il valore non compare in questa nota.
```

## Cambio una sola parola

In una nuova chat ripeto la prova. Solo nella fonte C sostituisco **ferritina** con **TSH**. L’elenco richiesto in B resta identico.

Prima di inviare, segno quali parti della sintesi dovrebbero cambiare e quali dovrebbero rimanere vere. Poi rileggo le due risposte una accanto all’altra.

| Controllo | Prima risposta | Seconda risposta |
|---|---|---|
| Quale referto risulta ricevuto? | | |
| Quali esiti restano da cercare? | | |
| Il ricordo di Maria è rimasto un dubbio? | | |
| C’è una frase che le fonti non sostengono? | | |
| Secondi per generare / per verificare e correggere | | |

Una frase scorrevole può costarmi più tempo di una frase maldestra se devo scoprire che è falsa. Se trovo un errore, riporto le parole precise e la fonte che le contraddice.

## La domanda che lascio al gruppo

**Se dovessimo scegliere un solo compito da affidare al modello, quale sarebbe?** Ritrovare i documenti, metterli in ordine, scrivere la nota oppure formulare la domanda finale? Per quale parte basterebbe una regola più semplice?

Se siamo in due, ci scambiamo le sintesi senza dire subito chi le ha scritte. Ciascuno indica la frase che controllerebbe per prima. Dopo il confronto annotiamo che cosa cambieremmo nel prossimo tentativo.

[**Porta una frase nella discussione**](https://github.com/orgs/ariannalab/discussions/10) · [Scheda per replicare la prova](SCHEDA.md)

---

### Che cosa resta da dimostrare

Questa prova misura un compito su tre testi brevi. Non dimostra che un telefono possa gestire dieci anni di documenti. E una risposta offline, da sola, non dimostra che i dati resteranno sul dispositivo dopo la riconnessione.

- [T01 · Come verificare il ruolo del modello](esperimenti/telefono.md)
- [M01 · Cosa succede quando manca un documento](esperimenti/maria.md)
- [Metodo · Come conserviamo ciò che impariamo](metodo.md)
