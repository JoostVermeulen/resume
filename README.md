# CV

De Nederlandstalige versie staat in `index.html`; de Engelstalige versie staat in
`en.html`. Open een van beide bestanden in een browser en gebruik de taalkeuze
om tussen de versies te wisselen. Beide pagina's gebruiken `style.css`.

Elke pagina heeft een knop "Download PDF" die verwijst naar
`cv-joost-vermeulen-nl.pdf` of `cv-joost-vermeulen-en.pdf`. Genereer deze
bestanden opnieuw na een inhoudelijke wijziging:

```powershell
$edge = "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"
& $edge --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="$PWD\cv-joost-vermeulen-nl.pdf" "file:///$PWD/index.html"
& $edge --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="$PWD\cv-joost-vermeulen-en.pdf" "file:///$PWD/en.html"
```
