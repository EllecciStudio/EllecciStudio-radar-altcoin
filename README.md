# EllecciStudio-radar-altcoin
AltSonar (radar delle altcoin) · Ellecci Studio

Stile: sistema di design Ellecci (DESIGN.md nei repository del tracker e del Trading Studio), colore principale viola #B79BEB.
Lo stile del kit sta nel blocco `<style id="es-kit">` di `index.html`.

**Kit Ellecci 3** (29/11/2026, lo stesso stile di VaultWatch scelto da Luigi, con il viola di AltSonar): blocco `<style id="es-kit3">` in fondo a `<head>` (vince su `es-kit` e `es-kit2`).
Sfondo quasi nero in uno strato fisso (`html::before`: su iPhone `background-attachment: fixed` non funziona), puntini solo in un angolo in alto (`html::after`), niente fascia né grana;
riquadri (`.kpi`, `.panel`, `.regime`, accesso) in vetro quasi trasparente con un anello sottile di luce iridescente (`::before` con la maschera); carattere **Outfit** sottile
ovunque, anche nei grafici; «Aggiorna», «Entra» e i segmenti scelti in **gel viola con il testo scuro**. Tema chiaro: stesso disegno con vetro bianco.

## Sonar delle altcoin (30/11/2026)
Forma particolare di AltSonar, scelta da Luigi: in cima all'app un disco a sonar (`drawSonar()` in `index.html`, sezione `#sonar`).
Ogni altcoin è un puntino: più è vicina al centro, più della sua offerta è in profitto; dentro il cerchio tratteggiato di parità (50%) è in guadagno.
L'arco di gel viola intorno al disco e il numero al centro sono la quota delle altcoin in guadagno; accanto, quali sono entrate o uscite dal cerchio negli ultimi 7 giorni.
L'angolo di ogni puntino dipende solo dal simbolo, così resta fermo tra un aggiornamento e l'altro. Il fascio di luce che gira si ferma con «riduci movimento».
