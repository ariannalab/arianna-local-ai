# Il modello sta davvero lavorando sul telefono? · T01

**Stato iniziale · Da eseguire.** Confrontiamo tre spiegazioni per una risposta offline. Potrebbe essere salvata, prodotta da una regola oppure generata da un modello locale.

## Prima della prova

Usa un ambiente di test separato, senza account personali, dati reali o accesso al fascicolo. Scegli un’app di prova che permetta di osservare quale modello viene caricato e di sospenderne l’uso in modo reversibile. Verifica prima compatibilità, fonte e condizioni d’uso del modello. Se mancano queste possibilità, puoi comunque documentare l’esperienza offline e indicarne i limiti.

Annota su [questa scheda](../SCHEDA.md) sistema operativo, memoria se nota, versione dell’app, modello esatto, formato, dimensione e impostazioni. Non servono identificativi univoci. Se usi un emulatore, dichiaralo separatamente.

## Una prova, tre condizioni

1. **Controllo.** Apri un documento salvato con le connessioni disattivate. Descrivi che cosa accade. Questo controlla la disponibilità del file.
2. **Modello attivo.** Dopo aver preparato l’ambiente, disattiva dati mobili, Wi-Fi e ogni altra connessione. Apri una sessione nuova. Inventa sul momento una parola e due orari. Prova la consegna sotto. Segna il tempo fino alla prima parola e al completamento. Se disponibili, registra l’avvio del modello e il conteggio dei token generati. Evita log contenenti dati personali.
3. **Modello escluso.** Nello stesso ambiente di prova, disabilita soltanto il modello con il controllo previsto dall’app. Ripeti in una sessione nuova con gli stessi dati e cache delle risposte disabilitata. Non cancellare archivi personali. Se il controllo non è disponibile, segna **non eseguito** e spiegane il motivo.

> Nel diario inventato [parola] ci sono due appuntamenti. Biblioteca alle [ora più tarda], mercato alle [ora più vicina]. Riscrivi il diario in ordine cronologico, conserva la parola e aggiungi una domanda su un dettaglio che manca.

Ripeti il confronto attivo/escluso tre volte, con coppie di orari diverse. Inverti l’ordine delle condizioni nel secondo giro. Se il modello è coinvolto, ci aspettiamo tracce di generazione e una differenza ripetibile rispetto al controllo. Un errore di avvio generico lascia il confronto inconcludente.

## Cosa possiamo sostenere?

| Osservazione | Conclusione prudente |
|---|---|
| Riapro il report | Il documento è accessibile offline. |
| La risposta usa dettagli inventati dopo la disconnessione | Il sistema tratta un input nuovo. Resta possibile una regola locale. |
| Tracce di inferenza coerenti e confronto ripetibile senza modello | Evidenza a favore dell’uso locale del modello in quella configurazione. |
| Il comportamento resta identico a modello escluso | Controllare cache, altri motori e validità del confronto. |

**La riconnessione è una prova separata.** Solo in un ambiente autorizzato e con testo fittizio, osserva quali operazioni di sincronizzazione si attivano quando torna la rete. Documenta intervallo e limiti di osservazione. L’assenza di traffico osservato non garantisce riservatezza futura né esclude l’uso dei dati per addestramento. Questi aspetti richiedono verifiche distinte prima di qualunque uso reale.

## Consegna per chi sviluppa, anche con Pi

Prepara un esempio minimo isolato con un interruttore reversibile per il modello e una modalità senza rete. Mantieni identiche interfaccia e consegna. Pubblica istruzioni ripetibili, versioni, limiti e risultati anche negativi. Distingui sempre esecuzione su telefono, emulatore e computer. Non modificare la demo in produzione.

[Prova successiva con Maria](maria.md) · [Decisioni aperte](../hao/CP-000.md)
