# protezione-emissioni-em
Analisi pratica di come ridurre le emissioni elettromagnetiche dei dispositivi. Approccio divulgativo ispirato a TEMPEST. Versione 3 – Continuous improvement.

# Protezione dalle emissioni elettromagnetiche – Approccio pratico

## Introduzione
Questo progetto analizza, a livello pratico e divulgativo, come ridurre le emissioni elettromagnetiche dei dispositivi e proteggere le informazioni.  
Si ispira ai concetti di TEMPEST (controllo delle emissioni non intenzionali), senza entrare in dettagli tecnici riservati.  

**Versione 3 – Continuous improvement.**

## Concetti base
- **TEMPEST**: disciplina che studia e controlla le emissioni elettromagnetiche non intenzionali dei dispositivi che elaborano informazioni.
- **Contromisure principali**: distanza, schermatura (shielding), filtraggio dei cavi.

## Tabella comparativa

| Pratica / Device                  | Livello di protezione | Perché                                      |
|-----------------------------------|-----------------------|---------------------------------------------|
| Laptop con chassis metallico      | Alto                  | Riduce le emissioni irradiate               |
| Cavo Ethernet schermato           | Alto                  | Riduce emissioni rispetto al Wi-Fi          |
| Modalità aereo                    | Medio                 | Disattiva le radio quando non necessarie    |
| Cavi con ferrite                  | Medio                 | Attenua interferenze e emissioni            |
| Distanza dal dispositivo          | Medio                 | Le emissioni diminuiscono con la distanza   |
| Laptop in plastica + Wi-Fi attivo | Basso                 | Maggiori emissioni irradiate                |

## Buone pratiche
1. Preferire la connessione Ethernet cablata invece del Wi-Fi quando possibile.
2. Usare dispositivi con chassis metallico.
3. Attivare la modalità aereo quando non si ha bisogno di connessione wireless.
4. Tenere i dispositivi a una certa distanza dal corpo.
5. Utilizzare cavi schermati quando disponibili.
6. Evitare di lasciare dispositivi inutilmente connessi in wireless.

## Esempio pratico
Un modo semplice per ridurre le emissioni è aumentare la distanza dal dispositivo.  
In linea generale, l’intensità del campo elettromagnetico diminuisce con la distanza (principio di attenuazione).  

Esempio qualitativo:
- A 10 cm dal dispositivo → esposizione più alta
- A 50 cm dal dispositivo → esposizione significativamente ridotta
- A 1 metro → esposizione ancora più bassa

Questo principio è alla base di molte contromisure TEMPEST (distanza + schermatura).

## Prossimi miglioramenti (Continuous Improvement)
- Aggiungere un piccolo script Python che simula la riduzione dell’intensità con la distanza.
- Inserire riferimenti più precisi a fonti pubbliche.
- Eventuale confronto tra diversi tipi di chassis (metallo vs plastica) con dati qualitativi.

## Limiti di questa versione
- Basata esclusivamente su informazioni pubbliche e divulgative.
- Non include misurazioni reali né dati sperimentali.
- Le valutazioni di “livello di protezione” sono qualitative.

## Note
- Progetto a livello studente, basato su informazioni pubbliche.
- Versione 3 – Continuous improvement.
- Non include misurazioni reali.

## Fonti
- Documentazione pubblica su TEMPEST / EMSEC
- Buone pratiche EMI/EMC