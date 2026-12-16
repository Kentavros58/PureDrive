# PureDrive — Sistema tipografico ufficiale

**Versione della specifica:** v0.8.151 · **Ambito:** tutte le 14 pagine e ogni futura sezione o scheda prodotto.

## Principio non derogabile

Un testo deve usare il **livello semantico già previsto**. Non creare nuove dimensioni, pesi o interlinee locali perché una pagina “sembri diversa”; utilizzare il ruolo corretto. Il tag HTML e il ruolo tipografico non sono necessariamente lo stesso (un `<p>` può essere una descrizione Hero H3).

**Font unico:** Exo 2. **Colori esistenti:** bianco/grigi e rosso già consolidati; la scala non modifica il colore per se stessa, fatta eccezione per il sottotitolo H4 maiuscolo rosso.

| Livello | Funzione | Dimensione (desktop / mobile) | Peso | Interlinea | Token CSS |
|---|---|---|---|---|---|
| **H1** | Hero, titolo in cima alla pagina (incluse due righe bianco/rosso) | `clamp(42px,5.9vw,82px)` / `clamp(39px,10vw,56px)` | Bold 700 | 1.04 | `--pd-text-h1` |
| **H2** | Titoli di sezione e affermazioni in evidenza | `clamp(32px,3.5vw,44px)` / `clamp(29px,8vw,35px)` | Bold 700 | 1.15 | `--pd-text-h2` |
| **H3** | Descrizione introduttiva della Hero | 18px / 18px | Regular 400 | 1.62 | `--pd-text-h3` |
| **H3 Bold** | Titoli brevi di card, riquadri informativi, componenti e di **tutte le CTA** | `clamp(20px,2.2vw,25px)` | Bold 700 | 1.23 | `--pd-text-h3-bold` |
| **H4 rosso** | Sottotitolo rosso **MAIUSCOLO** sotto un titolo breve di card | 16px / 16px | Bold 700 | 1.40 | `--pd-text-h4` + `.pd-type-h4-red` |
| **H4** | Tutti i paragrafi di lettura, compresi riquadri, tabelle, didascalie testuali, pulsanti e barra di navigazione | 16px / 16px | Regular 400 (solo le azioni mantengono enfasi visiva) | 1.66 (bottoni 1.32) | `--pd-text-h4` |
| **H5** | Etichette tecniche brevi, tag, intestazioni tabellari, metadati in poche parole | 12px / 12px | Peso originale del componente | 1.40 | `--pd-text-h5` |

Le variabili CSS originali sono reindirizzate ai token sopra per mantenere la compatibilità con il codice precedente.

## Regole pratiche per nuove pagine

1. Riutilizzare uno dei token CSS qui indicati oppure le classi semantiche `.pd-type-h1`, `.pd-type-h2`, `.pd-type-h3`, `.pd-type-h3-bold`, `.pd-type-h4`, `.pd-type-h4-red`, `.pd-type-h4-action`, `.pd-type-h5` già definite nel foglio globale.
2. **Non introdurre font-size hardcoded**, nemmeno per correggere uno spazio: per gli spazi utilizzare `gap`, `margin` e `padding`, lasciando invariata la tipografia.
3. Per il testo rosso nelle Hero utilizzare lo **stesso H1** della riga bianca, senza dimensioni ridotte. Le brevi frasi introduttive delle schede prodotto seguono **H3 Bold**, mentre il testo descrittivo completo segue **H3**. Per la riga rossa uppercase delle card utilizzare H4 rosso; i due impieghi sono diversi.
4. **Titoli delle CTA:** ogni riquadro `.pd-upgrade-cta` (navigazione, pagine prodotto, Download, Supporto) usa il livello **H3 Bold**, non H2. Anche i titoli dei riquadri «Profili SimHub» e «Progetti da costruire, non hardware da acquistare» nella panoramica PureHaptics usano H3 Bold. L'icona, il pulsante e il testo descrittivo mantengono le proprie categorie.
5. Paragrafi completi e note in frasi lunghe sono H4, **non H5**. H5 è riservato esclusivamente a parole, etichette e metadati brevi.
6. Eventuali titoli lunghi devono andare a capo su schermi stretti: non si crea un ulteriore font per farli stare su una sola riga. I testi delle card strette rimangono allineati a sinistra, senza giustificazione forzata.
7. Conservare colori, allineamenti, pesi semantici e animazioni dei componenti esistenti; non alterare testi inclusi in **immagini, SVG strumentazione, rendering animati, prezzi numerici e mockup PDF**.
8. In caso di nuovo componente, individuare prima il componente esistente con lo stesso scopo. Solo dopo inserirlo usando la medesima classe tipografica.

## Check obbligatorio per ogni release

- Verificare su desktop e smartphone tutti i titoli H1, i titoli H2, le Hero H3, le card H3 Bold, i sottotitoli rossi H4, i paragrafi H4 e i metadati H5.
- Controllare che la barra di navigazione e le CTA usino la dimensione H4, e le etichette di Download siano leggibili.
- Evitare overflow orizzontale, titoli troncati e dimensioni incoerenti nelle nuove schede.

**v0.8.151:** Il nuovo riquadro render del Progetto usa H4 per il testo descrittivo e nessun nuovo livello tipografico.


Nota v0.8.152: nessuna modifica alla gerarchia tipografica; aggiornato solo il linguaggio grafico della Hero Progetto.

**Aggiornamento v0.1.18 — note informative:** le note «Marchi e affiliazioni» di PureDash FH6 e PC2 e l'avviso «Progetti da costruire» nella panoramica PureHaptics usano ora lo stesso ruolo compatto per l'intestazione (**H5, 12 px**) e il corpo testuale completo **H4, 16 px**. È una scelta specifica per questi avvisi, non per le normali CTA o schede prodotto.


**Aggiornamento v0.1.19 — disclaimer:** eccezione specifica per i tre riquadri di avviso (PureHaptics, FH6, PC2). Sia il titolo in grassetto sia il paragrafo regolare usano **14 px** su desktop e mobile; restano immutate le altre scale tipografiche.

**Audit v0.3.37 — regole confermate:** H1/H2/H3/H4/H5 e font Exo 2 rimangono i livelli approvati. Le celle delle tabelle effetti Profili ora usano H4 (16 px), le intestazioni H5 (12 px). I testi nei riquadri **ampi** possono usare giustificazione su desktop; in card strette e su smartphone restano allineati a sinistra per evitare spazi irregolari. I disclaimer legali conservano i 14 px approvati. La distanza fra riquadri rimane **14 px** come token globale `--pd-card-gap`, distinta dai margini delle intestazioni e dagli spazi interni.
