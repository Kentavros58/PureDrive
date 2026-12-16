## Aggiornamento fotografie v0.8.156

Le 10 foto reali, corrette cromaticamente dall'autore, sono archiviate in `assets/photos` esattamente nella versione PNG fornita, senza ridimensionamento o ricompressione. Sono richiamate in tutte le gallerie dal medesimo file (nessuna copia duplicata). Per verificare quale foto corrispondeva a ogni vecchia posizione, consulta `MAPPATURA_FOTO.csv`.

# Foto e screenshot: comportamento standard PureDrive

Qualsiasi immagine in una sezione con `data-pd-gallery` usa il lightbox del sito.

La galleria screenshot PureDash e la galleria della postazione nella pagina Il Progetto sono già predisposte. Anche la pagina PureHaptics è già contrassegnata per accettare nuove immagini.

## Per inserire una foto nel riquadro Il Progetto

Inserisci nella card `.pd-photo-placeholder` un'immagine reale con tag `<img src="assets/postazione.jpg" alt="Postazione completa">`. Se la foto è presente, la card diventa cliccabile (anche da tastiera), mentre il segnaposto senza foto resta inattivo.

## Per aggiungere card fotografiche in PureHaptics

Usa una card `.pd-image-card` e inserisci un'immagine reale, per esempio:

```html
<article class="pd-spot pd-image-card">
  <img src="assets/shaker.jpg" alt="Bass shaker montato sulla postazione">
  <h3>PureHaptics Shakers</h3>
</article>
```

## Alta risoluzione facoltativa

Per aprire una foto più grande della miniatura, aggiungi `data-pd-full="assets/shaker-hires.jpg"` alla card oppure all'`img`. Il lightbox userà l'immagine ad alta risoluzione; senza questo attributo userà la foto già visibile.

Le illustrazioni CSS/SVG (dashboard animata, circuito, icona PureHaptics) non vengono aperte dal lightbox.

## Foto del rig (v0.8.35)

La pagina `#rig` ospita dieci fotografie reali in `assets/rig`. Le miniature sono ritagliate via CSS e cliccandole si apre la fotografia completa nella lightbox esistente. Le immagini originali sono preservate senza modifiche.
