# Piano episodi 3D INF - C++

Base: programma svolto 3D INF 2025/26. Ordine didattico dall'alto in basso.

Episodi pianificati: **35**.

Tipo: **C** concetto, **I** indovina l'output, **E** trova l'errore, **S** sfida guidata. Vedi `../PIANO.md`.

**Blocco A - Algoritmi** (grafica nuova: diagramma a blocchi)

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| A1 | C | Sequenza, selezione, iterazione | Tre mini-diagrammi con il gettone che li percorre | da fare |
| A2 | C | Massimo tra due numeri | Dal diagramma e pseudocodice al C++ | da fare |
| A3 | C | Somma da 1 a n nel diagramma | Il ciclo come freccia che torna indietro | da fare |

**Blocco B - Basi del C++**

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| B1 | C | Struttura di un programma | `#include`, `main`, `cout` | fatto (06) |
| B2 | C | Variabili e costanti | `int eta = 16;` e `const double PI` | fatto (01) |
| B3 | C | Tipi di dato | `int`, `double`, `char`, `bool` e le loro dimensioni | fatto (02) |
| B4 | C | Input e output | `cin` e `cout` (input simulato nel terminale) | da fare |
| B5 | C | Divisione intera e resto | `7 / 2` = 3, `7 % 2` = 1 | fatto (03) |
| B6 | C | Operatori relazionali e logici | `&&`, `||`, `!` con tabella di verità animata | fatto (07) |
| B7 | I | Indovina l'output: divisione | `double x = 7 / 2;` stampa 3 | fatto (04) |
| B8 | E | Trova l'errore: `=` o `==` | `if (x = 5)` assegna, non confronta | fatto (05) |

**Blocco C - Selezione**

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| C1 | C | if / else | Voto sufficiente o no | fatto (08) |
| C2 | C | else if a cascata | Fasce di voto | fatto (09) |
| C3 | C | switch e break | Menu a scelta multipla | fatto (10) |
| C4 | I | Indovina l'output: switch senza break | Il fall-through | fatto (11) |
| C5 | S | Sfida: massimo di tre numeri | Consegna, poi soluzione | da fare |

**Blocco D - Ripetizione**

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| D1 | C | while (contatore) | Conto alla rovescia | fatto (12) |
| D2 | C | for | Somma 1..4 | da rifare (versione precedente nello storico git, commit 9a4c1d9) |
| D3 | C | do-while | Menu che si ripete almeno una volta | da fare |
| D4 | C | Cicli annidati | Tabellina con righe e colonne | da fare |
| D5 | C | Contatori e accumulatori | Media di 5 voti | da fare |
| D6 | E | Trova l'errore: ciclo infinito | Manca l'incremento | da fare |
| D7 | S | Sfida: tabellina del 7 | Consegna e soluzione | da fare |

**Blocco E - Funzioni**

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| E1 | C | Funzioni con parametri e return | `int quadrato(int n)` | da fare |
| E2 | C | Sviluppo top-down | Un problema scomposto in 3 funzioni | da fare |
| E3 | C | Passaggio per valore e per riferimento | `perValore` contro `perRiferimento` | da rifare (versione precedente nello storico git, commit 9a4c1d9) |
| E4 | I | Indovina l'output: quale n stampa? | Due funzioni, una copia e un riferimento | da fare |

**Blocco F - Array**

| # | Tipo | Titolo | Esempio / idea | Stato |
|---|------|--------|----------------|-------|
| F1 | C | Array e indici | `int v[5]`, indici da 0 | da fare |
| F2 | C | Scorrere un array | `for` su `v[i]` | da fare |
| F3 | C | Massimo e somma in un array | Accumulatore e confronto | da fare |
| F4 | C | Ricerca lineare | Cerca un valore con `while` | da rifare (versione precedente nello storico git, commit 9a4c1d9) |
| F5 | E | Trova l'errore: fuori dall'array | `v[5]` in un array da 5: comportamento indefinito | da fare |
| F6 | C | Array a due dimensioni | Matrice 3x3 con righe e colonne | da fare |
| F7 | C | Scorrere una matrice | Due `for` annidati, riga per riga | da fare |
| F8 | C | `vector`: array dinamico (estensione) | `push_back`, `size` | da rifare (versione precedente nello storico git, commit 9a4c1d9) |
