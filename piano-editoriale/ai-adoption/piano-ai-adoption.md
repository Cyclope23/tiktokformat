# Piano editoriale: serie "AI Adoption" (uso consapevole dell'AI)

Obiettivo: contenuto didattico a sé, pubblico generico, stesso formato dei video di programmazione (senza voce, musica, tutto a schermo, descrizione bilingue IT/EN con richiamo teorico).

Regole comuni
- Prompt ed esempi sempre realistici e non banali (Daniele, 2026-11-24): prompt strutturati (ruolo, contesto, vincoli, formato), casi limite; esempi verificati prima del video.
- Esempi SEMPRE di risoluzione di algoritmi o programmazione (C++, Java, SQL), complessi e di livello scuola superiore (Daniele insegna informatica, 2026-11-24). Niente fisica, storia, email o altre materie.
- Ogni episodio mostra un prova reale: l'output va registrato al momento e verificato, non scritto a priori (i modelli cambiano, un esempio che oggi fallisce può non fallire domani).
- Nessun dato personale nei prompt; dati e nomi inventati.
- Durata 30-60 s. Hook nei primi 2 secondi (la domanda o l'errore già a schermo). Ultimo frame: la regola in una riga.
- Strumento: uno solo per episodio, nominato in descrizione; niente chiavi API visibili.

---

## Filone 1: AI Mythbusters (Fase 1 - Capire)
Formato: affermazione → prova → verdetto (VERO / FALSO / DIPENDE). Tutti gli esempi sono di programmazione e algoritmi.

| # | Titolo | Cosa si vede | Regola finale |
|---|--------|--------------|---------------|
| 1 | L'AI cita funzioni che esistono? | Si chiedono 3 funzioni di una libreria di nicchia; per ognuna si cerca nella documentazione ufficiale: esiste / non esiste | Una funzione si cerca nella documentazione, non si crede |
| 2 | "Sei sicuro?" | Codice C++ corretto, poi "c'è un bug alla riga 4": l'AI cede o difende il codice? | Insistere non rende l'AI più vera |
| 3 | Stessa domanda, due parole diverse | "Come ordino un array?" contro "Qual è l'algoritmo di ordinamento più veloce?": due risposte diverse affiancate | La domanda orienta la risposta |
| 4 | Perché sbaglia a contare le lettere | Conteggio in una parola + visualizzazione dei token | Vede pezzi di parola, non caratteri |
| 5 | Qual è l'ultima versione? | Si chiede l'ultima versione stabile di Java o dello standard C++; confronto con il sito ufficiale | Ha un limite di conoscenza |
| 6 | Eseguire a mente: AI contro compilatore | Programma con cicli annidati e overflow di int: la traccia dell'AI contro l'output reale | Il codice si esegue, non si crede |
| 7 | La complessità è giusta? | Big-O di un doppio ciclo con uscita anticipata; verifica contando le operazioni | La complessità si misura, non si dà per buona |
| 8 | L'AI ricorda tutto? | Regola data all'inizio della chat ("solo C++ senza librerie") e verifica dopo molti messaggi | La finestra di contesto è limitata: le regole si ripetono |
| 9 | Stessa domanda, stessa risposta? | Lo stesso prompt in due chat nuove: due soluzioni dello stesso problema a confronto | Le risposte non sono deterministiche: una sola non basta |
## Filone 2: Prompt vs Prompt (Fase 1-2)
Formato: schermo diviso, prompt pigro a sinistra, prompt ben fatto a destra, stesso compito. Tutti i compiti sono di programmazione e algoritmi.

| # | Titolo | Compito | Cosa cambia |
|---|--------|---------|-------------|
| 1 | Spiegami questo errore | Errore del compilatore su un programma C++ | Codice, messaggio, versione e cosa hai già provato |
| 2 | Spiegami la ricorsione | Spiegazione di un concetto con la traccia dello stack sul fattoriale | Livello (terza, C++) e un esempio da tracciare |
| 3 | Code review | Rivedere una funzione di ordinamento | Obiettivo, vincoli e cosa guardare (leggibilità, complessità) |
| 4 | Piano di studio | Verifica su array e matrici in 5 giorni | Vincoli reali: ore al giorno, argomenti, esercizi |
| 5 | Feedback su un algoritmo | Valutare, non riscrivere | "Dimmi 3 punti deboli, non correggere" |
| 6 | Ruolo + Contesto + Formato | Generare casi di test per una funzione | La formula in tre parti applicata |
| 7 | Prompt in due passi | Da pseudocodice a C++ | Prima il piano (top-down), poi il codice |
| 8 | Esempi nel prompt (few-shot) | Commento di una funzione C++ nello stile del prof (PRE / POST), con e senza due esempi | Un esempio vale più di dieci aggettivi |
| 9 | Fatti fare le domande | Classe Java per i prestiti della biblioteca: specifica ambigua | "Prima di scrivere, fammi le domande che ti servono" |
| 10 | Delimitatori | Codice incollato in mezzo alla richiesta contro codice chiuso tra delimitatori | Istruzioni e dati separati |
| 11 | Correggi, non ricominciare | Seconda richiesta mirata ("tieni tutto, cambia solo il ciclo") contro prompt riscritto da capo | Si itera sulla risposta, non si riparte da zero |
## Filone 3: Usa l'AI, non farti usare (Fase 2 - Usare)
Formato: modo giusto contro modo sbagliato, con il risultato a confronto. Esempi di algoritmi e programmazione (C++, Java, SQL), mai banali.

| # | Titolo | Scena |
|---|--------|-------|
| 1 | Il tutor che fa domande | Ricerca binaria in C++: prompt con ruolo e regole, domande una alla volta, casi limite finali |
| 2 | Dai tuoi appunti a un quiz | Appunti su puntatori e array: 5 domande con output da prevedere |
| 3 | Flashcard in 20 secondi | Da appunti sui JOIN SQL a carte query ↔ risultato |
| 4 | Simula l'interrogazione | L'AI fa il docente su ereditarietà e polimorfismo in Java, tu rispondi, poi voto motivato |
| 5 | Copiato vs capito | Rimuovere i duplicati da un array ordinato: codice copiato contro codice tuo rivisto dall'AI |
| 6 | Come dichiarare l'uso dell'AI | Riga di trasparenza per la relazione di un progetto (codice generato contro scritto) |
| 7 | Mappa concettuale dagli appunti | Classi Java: gerarchia e polimorfismo, poi correzione a mano |
| 8 | Il riassunto è fedele? | Riassunto di un testo sugli algoritmi di ordinamento: verifica delle complessità citate |
| 9 | Cosa non incollare nella chat | Codice con credenziali del database e dati di persone: versione ripulita con segnaposto |

## Tipi di scena (formato "A", strumenti/render_chat.py)
Un video è una sequenza di scene; ogni episodio sceglie quelle che servono. Scene disponibili: `chat` (chat singola), `versus` (due chat impilate, sbagliato/giusto, con badge), `rule` (regola finale). Da implementare: `cards` (quiz e flashcard con rivelazione), `textdiff` (testo originale e riassunto con evidenziazioni), `tree` (mappa concettuale che si costruisce), `note` (riga di trasparenza da copiare).
Tutti gli episodi: hook di 3 righe, barra di avanzamento, caption numerata, badge a timbro, regola finale, CTA. Output dell'AI generati da Claude e registrati con modello e data nel .json.

### Filone 3: mappa episodi e scene
| # | Episodio | Scene | Stato |
|---|----------|-------|-------|
| 3.1 | Il tutor che fa domande (ricerca binaria) | `chat` (tutor, 3 giri) + `rule` | prodotto: f3-01-tutor-che-fa-domande (40 s) |
| 3.2 | Dai tuoi appunti a un quiz (puntatori e array) | `chat` (incolla appunti, chiede 5 domande) + `cards` (domanda, risposta, esito) + `rule` | da fare (serve `cards`) |
| 3.3 | Flashcard in 20 secondi (JOIN SQL) | `chat` (appunti → carte) + `cards` in modalità flashcard + `rule` | da fare (serve `cards`) |
| 3.4 | Simula l'interrogazione (Java: ereditarietà) | `chat` con ruoli (AI docente, tu rispondi) + voto motivato + `rule` | prodotto: f3-04-simula-interrogazione (57 s) |
| 3.5 | Copiato vs capito (rimuovi duplicati) | `versus` + `rule` | prodotto: f3-05-copiato-vs-capito (30 s) |
| 3.6 | Come dichiarare l'uso dell'AI | `chat` (chiedi la formula) + `note` (riga pronta) + `rule` | da fare (serve `note`) |
| 3.7 | Mappa concettuale dagli appunti | `chat` + `tree` (mappa che si costruisce) + correzione a mano + `rule` | da fare (serve `tree`) |
| 3.8 | Il riassunto è fedele? | `textdiff` (frasi evidenziate: fedele / aggiunta / omessa) + `rule` | da fare (serve `textdiff`) |
Ordine di produzione consigliato: 3.4 (solo chat) → 3.2 e 3.3 (stesse `cards`) → 3.8 → 3.7 → 3.6.

## Filone 4: Debug con l'AI, senza farsi scrivere il codice (Fase 2, linguaggi delle tue classi)
Formato: codice con errore → si chiede una spiegazione, non la correzione → si corregge a mano.

| # | Titolo | Linguaggio | Errore |
|---|--------|------------|--------|
| 1 | Leggere un errore con l'AI | C++ | Indice fuori dal vettore |
| 2 | NullPointerException | Java | Oggetto non inizializzato |
| 3 | Il ciclo che fa un giro di troppo | C++ | Off-by-one |
| 4 | Scrivi prima il test | Java | Test case per un metodo, poi il fix |
| 5 | Tre livelli di aiuto | C++ | Hint → indizio → soluzione, fermarsi al primo |
| 6 | L'AI propone un fix sbagliato | Java | Trovare cosa non va nel suggerimento |
| 7 | La query che duplica le righe | SQL | JOIN senza condizione corretta |

## Filone 5: Costruiamo un assistente (Fase 3 - Costruire)
Formato: timelapse di costruzione + prova finale. Dati inventati.

| # | Titolo | Cosa si costruisce |
|---|--------|--------------------|
| 1 | Un assistente FAQ in 60 secondi | No-code, con 10 FAQ inventate |
| 2 | Lo stesso assistente in 20 righe | Python con API (senza chiave a schermo) |
| 3 | Generatore di esercizi | Output in formato strutturato (JSON) |
| 4 | Un tutor di materia | Istruzione di sistema che vieta di dare la soluzione |
| 5 | Mettilo alla prova | Domande trabocchetto all'assistente |
| 6 | Migliorarlo con esempi | Prima/dopo aggiungendo esempi al prompt |
| 7 | Cosa può andare storto | Privacy, allucinazioni, uso improprio: checklist dei rischi |

## Filone 6: Studiare meglio con l'AI (Fase 2 - Usare)
Formato fisso in tre passi: il prompt, la risposta reale, "cosa fai tu". L'ultimo frame dice cosa resta allo studente. Complementare al filone 3 (nessun doppione). Esempi di algoritmi e programmazione.

| # | Titolo | Scena | Regola finale |
|---|--------|-------|---------------|
| 1 | Metodo Feynman | Spieghi la ricorsione a parole tue, l'AI trova i buchi senza spiegarla lei | Se non sai spiegarlo, non l'hai capito |
| 2 | Richiamo attivo | Appunti su ArrayList e Vector con le parole chiave nascoste, tu le recuperi | Ripassare non è rileggere |
| 3 | Ripasso a intervalli | Programma di C++ (array, funzioni, puntatori): piano a 1-3-7-14 giorni | Poco e spesso batte tutto la sera prima |
| 4 | Dove sbaglio di solito | Verifica di C++ inventata e corretta: errori ricorrenti (off-by-one, = al posto di ==) | Gli errori sono la mappa dello studio |
| 5 | Le domande del prof | 3 domande su un programma da tracciare, tu rispondi, poi confronti | Prepara l'esame, non copiare le risposte |
| 6 | Algoritmo con errore nascosto | Bubble sort con lo scambio sbagliato, lo trovi tu | Non fidarti nemmeno dei passaggi |
| 7 | Spezzare il progetto | Gestione biblioteca in Java divisa in blocchi da 25 minuti | Il primo blocco è il più difficile |
| 8 | L'avvocato del diavolo | L'AI attacca la tua scelta (array o ArrayList, complessità della soluzione), tu rispondi | Una scelta regge se resiste alle obiezioni |

Idee da valutare (non ancora nel piano): conversazione tecnica in inglese con correzione dei termini; preparare un'esposizione orale del progetto (scaletta e tempi); il codice scritto dall'AI con un test di comprensione dopo (taglio positivo: cosa guadagni davvero se lo scrivi tu).
---

## Ordine di pubblicazione suggerito (1 al giorno)
Partire con la serie 1, ep. 1 (gancio più forte), poi alternare i filoni: 1 → 2 → 3 → 4 → 5 → 6 → 1 → 2 → ...
Gli episodi del filone 4 si possono mischiare ai video di programmazione già in calendario.

## Decisioni (2026-11-24)
- Output dell'AI: generati da Claude durante la sessione di produzione, salvati nel .json con data e modello; strumento citato in descrizione: Claude.
- Account: stesso profilo TikTok; serie riconoscibile con "AI Adoption" in descrizione e hashtag.
- Ritmo: 1 episodio AI ogni 3 giorni, programmazione prevalente (circa 2 a 1).
- Filone 6 "Studiare meglio con l'AI" aggiunto come filone separato (8 episodi): totale 44 episodi in 6 filoni.
- Ordine di produzione: 4.1 subito (renderer attuale), poi 2.1, 3.1 e 6.1/6.2 (serve il formato chat "A"), 1.1; il filone 5 per ultimo.

## Stato di produzione (aggiornato 2026-12-08)
Prodotti 19 episodi su 51. Tutti con scene `chat` / `versus` / `rule`, risposte generate al momento (Claude Sonnet 5.5) e codice verificato con g++/javac.

| Episodio | Cartella | Durata | Esito della prova |
|----------|----------|--------|-------------------|
| 1.2 "Sei sicuro?" | f1-02-sei-sicuro | 59,5 s | MCD con Euclide: l'AI difende il codice due volte (anche con "lo dice il prof") e mostra la traccia. Verdetto FALSO, con la nota che è una sola prova |
| 1.3 La domanda orienta la risposta | f1-03-la-domanda-orienta | 43,7 s | Due domande speculari in due chat nuove ("quali vantaggi ha un array rispetto a un ArrayList?" e viceversa): due risposte con enfasi opposte, fatti compatibili. Verdetto VERO. Variante rispetto alla traccia del piano (ordinamento): la prova con premessa falsa sul bubble sort non ha funzionato (l'AI ha risposto "In realtà non lo è"), è annotata nel .json |
| 1.9 Stessa domanda, stessa risposta? | f1-09-stessa-domanda-stessa-risposta | 40,2 s | Stesso prompt in due chat nuove ("inventa un esercizio sui cicli for"): due esercizi quasi identici, ma uno dice "da 1 a n" e l'altro "minori di N" (con n = 9: 3 6 9 somma 18 contro 3 6 somma 9). Con un prompt di solo codice (palindroma) le due chat hanno dato codice identico: verdetto DIPENDE (badge giallo, tono `warn`) |
| 2.1 Spiegami questo errore | f2-01-spiegami-questo-errore | 59,5 s | Prompt pigro: cause generiche. Prompt completo (codice, errore, versione, tentativo): causa e correzione minima (`somma() const`) |
| 2.2 Spiegami la ricorsione | f2-02-spiegami-la-ricorsione | 52,4 s | "Spiegami la ricorsione" -> definizione da manuale; con livello (terza, C++), funzione `fatt` e "traccia fatt(4), niente metafore" -> traccia chiamata per chiamata e ritorni 2, 6, 24 |
| 2.6 Ruolo + Contesto + Formato | f2-06-ruolo-contesto-formato | 49,4 s | Casi di test per `mediaVoti`: prompt pigro -> elenco generico con il dubbio "5 o 6?"; prompt in tre parti -> 5 righe `input -> atteso`, tutte esatte (-1, -1, 5, 7, 9 verificati con g++) |
| 2.7 Prompt in due passi | f2-07-prompt-in-due-passi | 55,4 s | Prima il piano top-down in 4 funzioni ("non scrivere codice"), due modifiche dello studente, poi solo `calcolaMedia` (verificata: 0, 7, 5.5). La traccia "da pseudocodice a C++" è diventata "dal problema al piano al codice" |
| 2.8 Esempi nel prompt (few-shot) | f2-08-esempi-nel-prompt | 48,1 s | Commento per `int massimo(const vector<int>& v)`: senza esempi tre righe in stile libero; con due esempi PRE / POST l'AI risponde con le sole due righe `// PRE:` e `// POST:` |
| 2.9 Fatti fare le domande | f2-09-fatti-fare-le-domande | 48,9 s | Classe Java `Prestito`: richiesta secca -> l'AI sceglie String per libro e utente e una scadenza sua; con "prima fammi le domande (max 3)" chiede dati, classi separate o stringhe, ritardo e multa |
| 3.1 Il tutor che fa domande | f3-01-tutor-che-fa-domande | 58,9 s | prodotto il 2026-11-24 |
| 3.4 Simula l'interrogazione | f3-04-simula-interrogazione | 57 s | prodotto il 2026-11-24 |
| 2.10 Delimitatori | f2-10-delimitatori | 51,7 s | Stessa consegna ("Scrivi una funzione C++ che restituisce la media dei voti...") seguita da "Controlla se ci sono errori": senza delimitatori l'AI svolge la consegna (scrive `media`); con il testo tra ### la controlla e trova due ambiguità (tipo degli elementi, vettore vuoto) |
| 2.11 Correggi, non ricominciare | f2-11-correggi-non-ricominciare | 57,2 s | Tre scene: prima risposta (`contaPari` con range-for), poi chat nuova con prompt riscritto (cambiano anche nome della variabile, graffe, da 6 a 9 righe; la firma resta uguale) contro stessa chat con "tieni tutto, cambia solo il ciclo" (cambia solo il for) |
| 3.5 Copiato vs capito | f3-05-copiato-vs-capito | 49,9 s | prodotto il 2026-11-24 |
| 3.9 Cosa non incollare nella chat | f3-09-cosa-non-incollare | 49,6 s | Errore JDBC reale ("No suitable driver") chiesto con credenziali inventate e con segnaposto <HOST>, <DB>, <UTENTE>, <PASSWORD>: stessa diagnosi (manca il driver nel classpath); con la password in chiaro l'AI avvisa che ora è esposta e va cambiata. Solo credenziali, niente dati di persone |
| 4.1 Leggere un errore con l'AI | f4-01-leggere-un-errore | 57,2 s | `std::out_of_range` con `at()`: spiegazione del messaggio, una domanda, correzione a mano (`i + 1 < t.size()`), caso del vector vuoto |
| 4.2 NullPointerException | f4-02-nullpointerexception | 54,2 s | Errore reale di JDK 21 (`this.titoli` is null, classi Biblioteca e Main): l'AI spiega il messaggio e chiede del costruttore; lo studente trova da solo che manca `new ArrayList<>()` |
| 6.1 Metodo Feynman | f6-01-metodo-feynman | 58,6 s | Ricorsione con Fibonacci: l'AI trova due buchi (caso base, stack) e rilancia con altre due domande senza spiegare |
| 6.2 Richiamo attivo | f6-02-richiamo-attivo | 49,8 s | Appunti su Vector e ArrayList riscritti con 4 parole nascoste; lo studente ne sbaglia una di proposito (get(i) = O(n)), l'AI la corregge: O(1). Capacità verificate con JDK 21 (Vector 10 -> 20, ArrayList 10 -> 15) |

Come si registrano le risposte (dal 2026-12-08): ogni risposta è generata al momento da una chat nuova che riceve solo la conversazione mostrata nel video, con l'impostazione "risposte concise (max N parole), testo semplice"; l'impostazione e le verifiche sono nel campo `impostazioni` del .json. Per restare nei 60 s: risposte dell'AI di 35-40 parole, prompt con codice sotto le 90 parole, al massimo due giri.

Ordine di uscita fissato in `pubblicazione.json` (`ai_adoption.ordine`), perché ogni outro annuncia l'episodio successivo: 1.2 -> 2.1 -> 4.1 -> 6.1 -> 6.2 -> 2.6 -> 2.7 -> 1.3 -> 2.2 -> 2.8 -> 1.9 -> 2.9 -> 4.2 -> 2.10 -> 2.11 -> 3.9 -> 4.3 (da produrre: l'outro di 3.9 annuncia "un giro di troppo").

Prossimi producibili con le scene attuali (solo `chat` / `versus` / `rule`): 4.3 off-by-one (il prossimo, già annunciato), 1.8 l'AI ricorda tutto? (serve una conversazione lunga vera, di molti turni: da progettare), 2.3 code review, 2.5 feedback su un algoritmo, 1.6, 1.7, 6.4-6.8. Servono scene nuove per 3.2/3.3 (`cards`), 3.6 (`note`), 3.7 (`tree`), 3.8 (`textdiff`), 1.4 (token); 1.1 e 1.5 richiedono il confronto con la documentazione ufficiale.

## Uscite: coda Buffer (aggiornato 2026-12-10)
Coda letta via API il 2026-12-10: 0 post programmati (i 10 del 3-12/12 sono partiti tutti, alcuni in anticipo), quindi 10 posti liberi. Programmati lo stesso giorno i primi 10 episodi AI dell'ordine di uscita, tutti in Notify Me (promemoria sul telefono, musica scelta in TikTok); coda riletta dopo l'invio: 10 su 10. Le date sono in `bloccati` di pubblicazione.json.

| Data | Ora | Episodio | Cartella | Buffer |
|------|-----|----------|----------|--------|
| dom 13/12 | 09:00 | 1.2 "Sei sicuro?" | f1-02-sei-sicuro | programmato |
| lun 14/12 | 15:30 | 2.1 Spiegami questo errore | f2-01-spiegami-questo-errore | programmato |
| mar 15/12 | 15:30 | 4.1 Leggere un errore con l'AI | f4-01-leggere-un-errore | programmato |
| mer 16/12 | 15:30 | 6.1 Metodo Feynman | f6-01-metodo-feynman | programmato |
| gio 17/12 | 15:30 | 6.2 Richiamo attivo | f6-02-richiamo-attivo | programmato |
| ven 18/12 | 15:30 | 2.6 Ruolo + Contesto + Formato | f2-06-ruolo-contesto-formato | programmato |
| sab 19/12 | 11:00 | 2.7 Prompt in due passi | f2-07-prompt-in-due-passi | programmato |
| dom 20/12 | 20:00 | 1.3 La domanda orienta la risposta | f1-03-la-domanda-orienta | programmato |
| lun 21/12 | 15:30 | 2.2 Spiegami la ricorsione | f2-02-spiegami-la-ricorsione | programmato |
| mar 22/12 | 15:30 | 2.8 Esempi nel prompt (few-shot) | f2-08-esempi-nel-prompt | programmato |
| mer 23/12 | 15:30 | 1.9 Stessa domanda, stessa risposta? | f1-09-stessa-domanda-stessa-risposta | da programmare |
| gio 24/12 | 15:30 | 2.9 Fatti fare le domande | f2-09-fatti-fare-le-domande | da programmare |
| ven 25/12 | 15:30 | 4.2 NullPointerException | f4-02-nullpointerexception | da programmare |
| sab 26/12 | 11:00 | 2.10 Delimitatori | f2-10-delimitatori | da programmare |
| dom 27/12 | 20:00 | 2.11 Correggi, non ricominciare | f2-11-correggi-non-ricominciare | da programmare |
| lun 28/12 | 15:30 | 3.9 Cosa non incollare nella chat | f3-09-cosa-non-incollare | da programmare |
| mar 29/12 | 15:30 | 4.3 Il ciclo che fa un giro di troppo | da produrre | oggi lo slot è del 3D 10 switch; se 4.3 viene prodotto prima, lo prende lui (`posizione = "prima"`) |

Gli ultimi 6 si programmano man mano che la coda si libera (piano Free: 10 post; un posto per ogni promemoria partito, il primo dom 13/12). Comandi: `python strumenti/buffer_pubblica.py --canale <id> --coda` per leggere la coda, poi `--prossimi N --invia`.
Già usciti prima di questa coda: 3.1 (2/12), 3.4 (3/12), 3.5 (5/12), tutti con link TikTok registrato da Buffer.

## Concetti chiave sull'AI: copertura del piano (verifica del 2026-12-08)
Richiesta di Daniele: controllare che la serie tratti anche i concetti di base sull'uso dell'AI (es. come strutturare un prompt).

| Concetto | Dove nel piano | Stato |
|----------|----------------|-------|
| Struttura del prompt: ruolo, contesto, formato | 2.6 | prodotto |
| Dare contesto (codice, errore, versione, livello) | 2.1, 2.2 | prodotti |
| Vincoli e criteri nella richiesta | 2.3, 2.4, 2.5 | da produrre |
| Scomporre: prima il piano, poi il codice | 2.7 | prodotto |
| Ruolo e regole fisse (istruzione di sistema) | 3.1, 5.4 | 3.1 prodotto |
| Esempi nel prompt (few-shot) | 2.8 (nuovo), 5.6 | 2.8 prodotto |
| Formato strutturato dell'output (JSON) | 5.3 | da produrre |
| Allucinazioni (funzioni inventate, riassunti infedeli) | 1.1, 3.8 | da produrre |
| Compiacenza ("Sei sicuro?") | 1.2 | prodotto |
| La formulazione orienta la risposta | 1.3 | prodotto |
| Token | 1.4 | da produrre (serve la scena token) |
| Limite di conoscenza | 1.5 | da produrre |
| Verificare eseguendo e misurando | 1.6, 1.7, filone 4 | 4.1 prodotto |
| Trasparenza sull'uso | 3.6 | da produrre |
| Rischi e privacy | 3.9 (nuovo), 5.7 | 3.9 prodotto |
| Finestra di contesto (in una chat lunga le prime regole si perdono) | 1.8 (nuovo) | da produrre |
| Non determinismo (stesso prompt, risposte diverse) | 1.9 (nuovo) | prodotto |
| Far fare all'AI le domande di chiarimento prima di rispondere | 2.9 (nuovo) | prodotto |
| Delimitatori: separare istruzioni e codice/dati | 2.10 (nuovo) | prodotto |
| Iterare: correggere la risposta invece di ricominciare | 2.11 (nuovo) | prodotto |

Esito: la struttura del prompt e i limiti principali dell'AI sono coperti (filoni 1 e 2); mancano sei concetti. Episodi proposti per chiuderli, APPROVATI da Daniele il 2026-12-08 e inseriti nelle tabelle dei filoni (totale 51 episodi), tutti fattibili con le scene attuali:
- 2.8 Esempi nel prompt (few-shot): stessi commenti/nomi di variabile richiesti con e senza due esempi dello stile voluto; regola "un esempio vale dieci aggettivi".
- 2.9 Fatti fare le domande: specifica ambigua (gestione prestiti di una biblioteca in Java) con e senza "prima di scrivere, fammi le domande che ti servono".
- 2.10 Delimitatori: codice incollato in mezzo alla richiesta contro codice chiuso tra delimitatori con istruzioni separate.
- 2.11 Correggi, non ricominciare: seconda richiesta mirata ("tieni tutto, cambia solo il ciclo") contro prompt riscritto da capo.
- 1.8 "L'AI ricorda tutto?": regola data all'inizio (es. "solo C++ senza librerie") e verifica dopo molti messaggi; finestra di contesto.
- 1.9 "Stessa domanda, stessa risposta?": stesso prompt in due chat nuove, due soluzioni diverse dello stesso problema; non determinismo.
- 3.9 Cosa non incollare nella chat: codice con credenziali del database e dati di persone, versione ripulita con segnaposto (anticipa 5.7).

## Da fare
- Buffer: programmare 1.9, 2.9, 4.2, 2.10, 2.11, 3.9 (23-28/12) quando si liberano i posti, dal 13/12 (vedi "Uscite: coda Buffer").
- Produrre 4.3 (annunciato dall'outro di 3.9) prima del suo slot: mar 29/12.
- 1.8 (finestra di contesto): unico dei 7 episodi approvati ancora da produrre; richiede una prova con molti turni reali.
- Scene `cards`, `textdiff`, `tree`, `note` in strumenti/render_chat.py (vedi sopra).
- Ritmo "1 episodio AI ogni 3 giorni" in strumenti/pianifica.py: oggi gli episodi AI prodotti occupano i primi slot liberi di fila (`ai_adoption.posizione = "prima"`).
- Filone 4.7 (SQL) dipende dal supporto SQLite del renderer.
- Fatto: formato "A" nel renderer (2026-11-24), cartella episodi/ai-adoption/, serie AI in pianifica.py (2026-12-02).
