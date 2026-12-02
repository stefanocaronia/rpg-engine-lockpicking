# Scassinare per complessità

Regole per scassinare una serratura nella quinta edizione, da giocare anche su carta: adattate da Stefano Caronia dal [minigioco di scasso di Bob World Builder](https://www.youtube.com/watch?v=mUFjX2Hhw4A). L'estensione `@rpgengine/lockpicking` tira i dadi e tiene il conto del tentativo.

## Complessità e tiri per scassinare

Invece di tirare un d20 e confrontarlo con la CD, si tirano diversi d6. Una trappola resta una prova con il d20. Il numero di d6 si legge in questa tabella:

| CD serratura | Arnesi richiesti | Complessità / turni | d6 con competenza | d6 senza competenza | Tempo con competenza |
| :---: | :---: | :---: | :---: | :---: | ---: |
| 5 | | 1 | 2 - Des | 4 | 6 s |
| 10 | | 2 | 4 - Des | 8 | 12 s |
| 15 | Sì | 3 | 6 - Des | 12 | 18 s |
| 20 | Sì | 4 | 8 - Des | 16 | 24 s |
| 25 | Sì | 5 | 10 - Des | 20 | 30 s |
| 30 | Sì | 6 | 12 - Des | 24 | 36 s |

- **CD serratura** = la CD della serratura arrotondata a 5 (13 diventa 15, 12 diventa 10). La CD è della serratura, decisa da com'è fatta, mai da chi la scassina.
- **Complessità** = CD serratura / 5.
- **d6 da tirare** = Complessità × 2 − Destrezza\*.

\*Solo un ladro può togliere dadi con il suo modificatore di Destrezza, perché scassinare è il suo mestiere; mai più di 2, e un modificatore negativo non ne aggiunge. Se non resta nessun dado, la serratura si apre con un'azione, senza tiro.

La **Complessità** dice quanti d6 tirare per aprire la serratura, e quanti turni servono. Nei **turni** (in combattimento) si tirano **2d6** a turno; fuori dai turni si possono tirare tutti di seguito o insieme, impiegando il tempo necessario: 6 secondi ogni 2 dadi.
Se esce un **1** è un **fallimento**: la serratura si resetta e si ricomincia.

## Fallimenti

I fallimenti di fila hanno conseguenze:

- **Primo fallimento**: la serratura *si resetta e si ricomincia*.
- **Secondo fallimento**: la serratura si resetta e mostra *i segni dello scasso*.
- **Terzo fallimento**: la serratura si resetta e *la complessità aumenta di 1* (si sta rovinando); gli arnesi restano richiesti per la CD di partenza.
- **Quarto fallimento**: la serratura *si blocca* e non si può più proseguire. Se non si supera la CD originale della serratura con una prova di Destrezza, *si rompono anche gli arnesi da scasso*.

Il master può decidere che la serratura si rompa prima, che non si blocchi mai, o altro che abbia senso nel gioco.
Tirando tutti i dadi insieme, anche se esce più di un 1, il fallimento è uno solo.

## Senza competenza

Chi non ha competenza negli **arnesi da scasso** può provare solo con un attrezzo: arnesi, cacciavite, coltello, mai a mani nude. Tira **Complessità × 4** d6, senza sostituzioni, e impiega il doppio del tempo.
La serratura si **blocca al primo fallimento** (al secondo se la CD è 5).

## Competenza e sostituzioni

Chi ha competenza negli **arnesi da scasso** ha tante **sostituzioni** (reroll) quanto il suo bonus di competenza, e le recupera con un riposo breve.
In un tentativo se ne usano **al massimo 1** (**2** con Maestria negli arnesi).
Se, tirando tutti i dadi insieme, esce più di un 1, per evitare il fallimento servono tante sostituzioni quanti sono gli 1; se non bastano, non se ne spende nessuna ed è un fallimento.

---

Scassinare per complessità, adattato da Stefano Caronia dal minigioco di scasso di Bob World Builder, è sotto licenza [Creative Commons Attribuzione 4.0](https://creativecommons.org/licenses/by/4.0/deed.it) (CC BY 4.0): si può copiare, adattare e distribuire, anche a fini commerciali, citando «Lockpicking by complexity, adapted by Stefano Caronia from Bob World Builder's lockpicking minigame, CC BY 4.0» e dicendo cosa si è cambiato. Compatibile con la quinta edizione.
