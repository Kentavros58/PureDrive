# PureDrive — PureHaptics Profiles

**Documento di riferimento per lo sviluppo del sito e delle schede prodotto**  
Lingua: italiano · Aggiornamento: 10 dicembre 2026

## 1. Contesto e obiettivo

PureHaptics è la famiglia di profili SimHub di PureDrive, dedicata al feedback aptico attraverso bass shaker e motorini di vibrazione. I profili sono utilizzabili anche da chi possiede già un proprio impianto, indipendentemente dai progetti hardware DIY di PureDrive.

La gamma comprende 8 profili: 6 gratuiti e 2 a pagamento.

| Famiglia | Profilo | Distribuzione |
|---|---|---|
| Shakers | CORE — Any Game | Gratuita |
| Shakers | FH6 BASIC | Gratuita |
| Shakers | FH6 PREMIUM | A pagamento |
| Shakers | PC2 BASIC | Gratuita |
| Shakers | PC2 PREMIUM | A pagamento |
| Motors | CORE — Any Game | Gratuita |
| Motors | FH6 | Gratuita |
| Motors | PC2 | Gratuita |

FH6 = Forza Horizon 6; PC2 = Project CARS 2. CORE indica un profilo non vincolato a un singolo gioco, la cui effettiva funzionalità dipende dalla telemetria disponibile in SimHub.

### Filosofia di prodotto

- **CORE:** universalità, semplicità, compatibilità. Gli Shakers CORE utilizzano esclusivamente effetti nativi SimHub.
- **BASIC:** calibrazione specifica per gioco, effetti essenziali, formule correttive dove necessarie e bilanciamento statico. Prodotti autonomi, non demo intenzionalmente limitate.
- **PREMIUM:** effetti avanzati, formule personalizzate, fine tuning e soprattutto Dynamic Priority Mixer, esclusivo delle edizioni Premium.
- **Motors:** tre configurazioni gratuite con gli stessi effetti e logiche, ma tarature differenti.

Principio commerciale: il BASIC deve convincere per la sua qualità; il PREMIUM deve convincere per ciò che aggiunge.

## 2. Legenda delle tabelle

- **Nativo** = effetto standard SimHub incluso.
- **Custom** = effetto con formula PureHaptics incluso.
- **—** = non incluso.
- **?** = presenza da confermare sul file definitivo.
- **Off** = effetto presente ma disattivato di default.

I gruppi delle tabelle comparative Shakers sono normalizzati per facilitare il confronto: nelle BASIC i gruppi effettivi sono ENGINE, WHEELS e ROAD & DYNAMICS. I codici PHxx possono differire tra BASIC e PREMIUM: per confrontare gli effetti usare il loro nome funzionale, non il numero PH.

## 3. PureHaptics Shakers CORE — Any Game

Gratuito, 10 effetti attivi, tutti nativi SimHub. Nessuna formula custom e nessun Dynamic Priority Mixer. Taratura derivata dalla media matematica delle configurazioni FH6 e PC2 BASIC, mantenendo gli effetti nativi presenti in un solo gioco e arrotondando i gain al multiplo di 5 più vicino.

| Gruppo | Effetto | Tipo |
|---|---|---|
| ENGINE | Engine Vibration | Nativo |
| ENGINE | RPMs | Nativo |
| ENGINE | Gear Shift | Nativo |
| WHEELS | Wheel Slip – Throttle | Nativo |
| WHEELS | Wheel Slip – Brake | Nativo |
| WHEELS | Wheels Lock | Nativo |
| WHEELS | Traction Loss | Nativo |
| ROAD & DYNAMICS | Road Rumble | Nativo |
| ROAD & DYNAMICS | Road Impacts | Nativo |
| ROAD & DYNAMICS | Speed | Nativo |
| | **Totale effetti attivi** | **10** |

## 4. PureHaptics Shakers FH6 — BASIC vs PREMIUM

BASIC: 11 effetti (9 nativi, 2 custom), gratuita, senza mixer dinamico. PREMIUM: 20 effetti (8 nativi, 12 custom) secondo lo schema concordato, con mixer dinamico; conteggio provvisorio in attesa di verifica del file definitivo.

| Gruppo | Effetto | BASIC | PREMIUM |
|---|---|---|---|
| ENGINE | Engine Vibration | Nativo | Nativo |
| ENGINE | RPMs | Nativo | Nativo |
| ENGINE | Gear Shift | Nativo | Nativo |
| ENGINE | Engine Load Rumble | — | Custom |
| ENGINE | Dynamic Throttle | — | Custom |
| ENGINE | Engine Braking Front | — | Custom |
| ENGINE | Neutral Free-Rev | — | Custom |
| ENGINE | Engine Braking Rear | — | Custom |
| BRAKE & LOCK | Brake Pressure | — | Custom |
| BRAKE & LOCK | Wheels Lock | Nativo | Nativo |
| WHEEL SLIP | Wheel Slip – Throttle | Nativo | Nativo |
| WHEEL SLIP | Wheel Slip – Brake | Nativo | Nativo |
| WHEEL SLIP | Traction Loss | Nativo | Nativo |
| WHEEL SLIP | Understeer Front | — | Custom |
| WHEEL SLIP | Oversteer Rear | — | Custom |
| ROAD | Surface Feedback | Custom | Custom |
| ROAD | Asphalt Rolling Ambience | — | Custom |
| DYNAMICS | Road Impacts | Nativo | Nativo |
| DYNAMICS | Speed | Nativo | ? |
| DYNAMICS | High-Speed Rush | — | Custom |
| DYNAMICS | Collision Impact | Custom | Custom |
| | **Totale effetti attivi** | **11** | **20 (provvisorio)** |
| | Dynamic Priority Mixer (funzionalità, non effetto) | No | Sì |

Effetti custom BASIC: PH01 Surface Feedback; PH02 Collision Impact. Mantengono le correzioni telemetriche utili, senza dipendenze dal mixer Premium. Speed è stato aggiunto alla BASIC durante la taratura; la sua eventuale presenza nella PREMIUM non è confermata.

## 5. PureHaptics Shakers PC2 — BASIC vs PREMIUM

BASIC: 10 effetti (6 nativi, 4 custom), gratuita, senza mixer dinamico. PREMIUM: 19 effetti (5 nativi, 14 custom) secondo la ricostruzione delle modifiche successive, con mixer dinamico; conteggio provvisorio in attesa di verifica del file definitivo.

| Gruppo | Effetto | BASIC | PREMIUM |
|---|---|---|---|
| ENGINE | Engine Vibration | Nativo | Nativo |
| ENGINE | RPMs | Nativo | Nativo |
| ENGINE | Gear Shift | Nativo | Nativo |
| ENGINE | Engine Load Rumble | — | Custom |
| ENGINE | Dynamic Throttle | — | Custom |
| ENGINE | Engine Braking Front | — | Custom |
| ENGINE | Neutral Free-Rev | — | Custom |
| ENGINE | Engine Braking Rear | — | Custom |
| BRAKE & LOCK | Brake Pressure | — | Custom |
| BRAKE & LOCK | Wheels Lock | Custom | Custom |
| WHEEL SLIP | Wheel Slip – Throttle | Custom | Custom |
| WHEEL SLIP | Wheel Slip – Brake | Custom | Custom |
| WHEEL SLIP | Traction Loss | Nativo | Nativo |
| WHEEL SLIP | Understeer Front | — | Custom |
| WHEEL SLIP | Oversteer Rear | — | Custom |
| ROAD | Road Rumble | Nativo | Nativo |
| ROAD | Asphalt Rolling Ambience | — | Custom |
| DYNAMICS | Speed | Nativo | ? |
| DYNAMICS | High-Speed Rush | — | Custom |
| DYNAMICS | Collision Impact | Custom | Custom |
| | **Totale effetti attivi** | **10** | **19 (provvisorio)** |
| | Dynamic Priority Mixer (funzionalità, non effetto) | No | Sì |

Effetti custom BASIC: PH01 Wheel Slip – Throttle; PH02 Wheel Slip – Brake; PH03 Wheels Lock; PH04 Collision Impact. PC2 richiede più formule correttive specifiche per interpretare la telemetria. La transizione locale tra slip in frenata e bloccaggio è stata preservata: è una correzione funzionale, non il mixer globale. Speed è stato aggiunto alla BASIC durante la taratura; la sua eventuale presenza nella PREMIUM non è confermata.

## 6. Comparativa commerciale Shakers

| Caratteristica | CORE | BASIC | PREMIUM |
|---|:---:|:---:|:---:|
| Distribuzione gratuita | Sì | Sì | No |
| Configurazione Any Game | Sì | No | No |
| Calibrazione specifica per gioco | No | Sì | Sì |
| Effetti nativi SimHub | Sì | Sì | Sì |
| Formule correttive custom | — | Sì | Sì |
| Effetti avanzati del motore | — | — | Sì |
| Feedback avanzato della frenata | — | — | Sì |
| Sottosterzo e sovrasterzo dedicati | — | — | Sì |
| Collision Impact custom | — | Sì | Sì |
| Immersività avanzata | — | — | Sì |
| Personalizzazione standard tramite SimHub | Sì | Sì | Sì |
| Fine tuning delle formule | — | Limitato | Avanzato |
| Bilanciamento statico | Sì | Sì | — |
| **Dynamic Priority Mixer** | **—** | **—** | **Sì** |

## 7. PureHaptics Motors — CORE, FH6 e PC2

Tutte e tre le configurazioni sono gratuite. Condividono quattro effetti attivi (tre nativi e uno custom), più un effetto nativo disattivato di default. Cambiano le intensità di calibrazione. La CORE è ottenuta dalla media dei valori FH6 e PC2.

| Gruppo | Effetto | CORE | FH6 | PC2 |
|---|---|---|---|---|
| SHIFTER | Gear Shift | Nativo | Nativo | Nativo |
| BRAKE | Wheels Lock | Nativo | Nativo | Nativo |
| BRAKE | Wheels Slip | Nativo | Nativo | Nativo |
| BRAKE | Wheels Spin and Lock | Off | Off | Off |
| HANDBRAKE | PHM01 – Handbrake | Custom | Custom | Custom |
| | **Totale effetti attivi** | **4** | **4** | **4** |

La formula Handbrake è mantenuta anche nella CORE, in quanto utilizza una proprietà standard SimHub (`[Handbrake] >= 25`), senza dipendenze specifiche da FH6 o PC2. La sua disponibilità effettiva dipende dalla telemetria del gioco.

### Differenze di calibrazione Motors

| Gruppo / effetto | CORE | FH6 | PC2 |
|---|---:|---:|---:|
| Shifter – Gain gruppo | 90% | 100% | 80% |
| Gear Shift | 100% | 100% | 100% |
| Brake – Gain gruppo | 80% | 100% | 60% |
| Wheels Lock | 100% | 100% | 100% |
| Wheels Slip | 85% | 85% | 85% |
| Wheels Spin and Lock (Off) | 100% | 100% | 100% |
| PHM01 – Handbrake | 90% | 100% | 80% |

## 8. Catalogo riepilogativo

| Profilo | Nativi attivi | Custom attivi | Totale attivi | Mixer | Distribuzione |
|---|---:|---:|---:|---|---|
| Shakers CORE | 10 | 0 | 10 | No | Free |
| Shakers FH6 BASIC | 9 | 2 | 11 | No | Free |
| Shakers FH6 PREMIUM | 8 | 12 | 20* | Sì | Paid |
| Shakers PC2 BASIC | 6 | 4 | 10 | No | Free |
| Shakers PC2 PREMIUM | 5 | 14 | 19* | Sì | Paid |
| Motors CORE | 3 | 1 | 4 | No | Free |
| Motors FH6 | 3 | 1 | 4 | No | Free |
| Motors PC2 | 3 | 1 | 4 | No | Free |

\* Conteggi Premium provvisori: non includono Speed, la cui presenza è da verificare. Wheels Spin and Lock disattivato non è conteggiato tra gli effetti attivi Motors.

## 9. Indicazioni per il sito PureDrive

### Posizionamento Premium: tre pilastri principali

1. **Dynamic Priority Mixer** — elemento distintivo principale. Gestisce dinamicamente le priorità e le interazioni fra gli effetti aptici, attenuando gli effetti secondari quando necessario per rendere più leggibili quelli prioritari.
2. **Advanced Haptic Effects** — maggiore ricchezza, profondità e caratterizzazione del feedback della vettura mediante effetti e formule custom.
3. **Advanced Customization & Fine Tuning** — possibilità di adattare il comportamento aptico alla configurazione hardware e alle preferenze individuali. Non promettere parametri specifici di configurabilità non ancora verificati nei file definitivi.

La **Game-Specific Calibration** è un valore condiviso da BASIC e PREMIUM. Le BASIC conservano le formule correttive necessarie (ad esempio per falsi positivi degli impatti); l'esclusività Premium riguarda soprattutto la maggiore sofisticazione degli effetti e il motore decisionale globale.

### Visualizzazione del Dynamic Priority Mixer

Realizzare una rappresentazione grafica comparativa, eventualmente animata, per spiegare la differenza tra bilanciamento statico e dinamico. Esempio concettuale: tre tracce Engine, Road, Wheel Slip; quando interviene Wheel Slip, nella BASIC le altre tracce mantengono la loro intensità (bilanciamento statico), mentre nella PREMIUM il mixer può attenuare temporaneamente gli effetti secondari per dare risalto al feedback prioritario. Etichettare il render come illustrativo: non rappresenta una misura reale né garantisce che l'esempio corrisponda esattamente a tutte le logiche del mixer.

Il messaggio commerciale deve concentrarsi sulla gestione e sulla distinguibilità delle informazioni aptiche, non soltanto sul numero di effetti.

### Organizzazione proposta delle schede prodotto

- Shakers: scheda CORE e confronti BASIC/PREMIUM dedicati a FH6 e PC2.
- Motors: una scheda con tre configurazioni gratuite scaricabili (CORE, FH6, PC2).
- Integrare le tabelle degli effetti, il confronto funzionale, la grafica del mixer e il disclaimer sulla calibrazione.
- Una Quick Calibration Guide per i profili è una proposta di documentazione, non un contenuto già confermato come completato.
- Tono professionale, concreto, senza superlativi gratuiti né promesse di compatibilità universale assoluta.

## 10. Disclaimer — Calibrazione e adattamento alla propria postazione

Testo proposto per le schede prodotto:

> I profili PureHaptics sono sviluppati, testati e calibrati su una postazione reale, con l'obiettivo di offrire un feedback aptico equilibrato, distinguibile e coerente con la telemetria del gioco.
>
> Ogni postazione, tuttavia, presenta caratteristiche hardware e meccaniche differenti. Il numero e il posizionamento dei dispositivi, la struttura del simulatore, l'amplificazione e la propagazione delle vibrazioni possono influenzare sensibilmente il risultato finale.
>
> I profili costituiscono una base di partenza già ottimizzata, ma potrebbero richiedere regolazioni individuali di intensità, frequenze, curve di risposta e distribuzione degli effetti per ottenere un risultato ottimale sulla propria configurazione.
>
>  sono personalizzabili attraverso SimHub, consentendo all'utente di adattare il feedback aptico alle caratteristiche della propria postazione e alle proprie preferenze di guida.

Contesto tecnico: nella postazione di sviluppo sono emerse ridondanze delle vibrazioni sulla pedana, compensate mediante tarature e formule. Altre strutture potrebbero richiedere interventi differenti. Non promettere una configurazione perfetta per qualsiasi postazione.

## 11. Stato delle versioni e limiti di verifica

Le versioni di riferimento consolidate nella conversazione sono Shakers CORE, FH6 BASIC, PC2 BASIC, Motors FH6 e Motors PC2 v0.9 beta. Motors CORE è stata creata come v0.1 e successivamente considerata funzionalmente completa dall'utente; il suo numero di versione finale non è stato confermato. I numeri di versione dei due Premium definitivi non sono qui verificati. Non dichiarare una release 1.0 già pubblicata.

Per questo documento è stata ripresa la comparativa concordata nella conversazione. Gli elenchi Shakers CORE e BASIC sono stati ricontrollati nei file v0.2 tarati ancora disponibili; gli effetti e i gain Motors FH6/PC2 nei due file sorgente ancora disponibili. I conteggi della Motors CORE derivano dalla fusione documentata in precedenza. I file Premium definitivi e alcuni altri allegati generati in precedenza non sono disponibili nella sessione attuale: ricaricarli per una verifica diretta prima di pubblicare conteggi e tabelle Premium come definitivi. In particolare, verificare la presenza di Speed e la numerazione PH dei Premium. Non colmare automaticamente tali incertezze.

## 12. Istruzione per la chat destinataria

Utilizza questo documento come riferimento per la sezione Profiles del sito PureDrive e per le schede prodotto. Preserva le distinzioni CORE/BASIC/PREMIUM, le tabelle degli effetti, la centralità del Dynamic Priority Mixer, il valore della calibrazione specifica e il disclaimer hardware. Le informazioni esplicitamente provvisorie devono rimanere tali fino alla verifica dei profili definitivi.
