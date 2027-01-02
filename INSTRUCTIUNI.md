# Andrei Pascariu — Portofoliu V3

## 1. Actualizarea GitHub Pages

Arhiva include ultima versiune a catalogului transmisă de tine: 66 de lucrări, 71 de fișiere imagine. Toate imaginile rămân identice byte cu byte. Codul site-ului pornește din V2 și include noile funcții.

1. Dezarhivează arhiva într-un folder nou.
2. Deschide index.html în Chrome/Edge pentru o verificare locală.
3. În GitHub, repository → Code → Add file → Upload files.
4. Încarcă **index.html, style.css, gallery.js, editor.html, catalog.js și folderul images** (întreg; verifică paths images/…). Dacă toate fotografiile din ultima actualizare sunt deja în repository, sunt suficiente cele cinci fișiere HTML/CSS/JS de mai sus, deoarece numele și conținutul imaginilor nu s-au schimbat.
5. Commit changes în main. Așteaptă publicarea și reîncarcă pagina (Ctrl+F5).
6. Păstrează folderul complet local: îl vei folosi în editor. Nu încărca arhiva ZIP în GitHub direct.

## 2. Administrare serii
- Deschide editor.html în Chrome sau Edge.
- Apasă Import folder portofoliu → selectează folderul complet V3, cu catalog.js și images.
- Deschide **Administrare serii și text introductiv** (sub lista lucrărilor).
- Selectează o serie. Modifică descrierea în FR, EN, RO. Textul este afișat automat pe fișa fiecărei lucrări din acea serie și când deschizi albumul.
- Textul introductiv se editează separat.
- Dacă schimbi numele întregii serii, folosește **Redenumește seria în toate lucrările** din aceeași secțiune, nu modificarea manuală a fiecărei fișe.
- Sunt preconfigurate și unele serii fără lucrări momentan (vizibile doar în editor, până când adaugi lucrări).

## 3. Tematică și stil
În fișa unei lucrări, la **Tematică și stil artistic**, apasă + Etichetă nouă. Completează FR/EN/RO pentru fiecare cuvânt-cheie. Repetă pentru mai multe etichete. Poți reutiliza o etichetă existentă din selector.
Exemplu: Cubisme / Cubism / Cubism + Surréalisme / Surrealism / Suprarealism.
Vizitatorul poate selecta mai multe etichete simultan; selecția este cumulativă (AND: lucrarea trebuie să aibă toate etichetele selectate), împreună cu celelalte filtre.

## 4. Fotografia de copertă (banner)
- Deschide **Copertă, biografie, expoziții și contact**.
- Apasă + Adaugă fotografia de copertă și selectează o poză locală.
- Ideal: imagine panoramică, aproximativ 3:1, ex. 1800 × 550 px. Dacă proporția diferă, bannerul decupează central imaginea pentru afișare, fără a altera fișierul original.
- Coperta este independentă de opere; nu devine o lucrare în galerie.
- Dacă o elimini, site-ul revine la imaginea principală automată din galerie.

## 5. Exportul ulterior
Apasă Export ZIP (catalog + fotografii), dezarhivează și încarcă în GitHub noul catalog.js și folderul images. Copiază-le și în folderul local, peste versiunile precedente, păstrând editor.html și celelalte fișiere de cod. Coperta este exportată automat în folderul images. Editorul lucrează offline.

## Note
- Au fost mutate doar cele 11 descrieri identice din seria Philosophes; celelalte descrieri individuale, titluri, date, poze și informații ale profilului au fost păstrate.
- Descrierile seriilor Bibliophiles și J’ai hâte de voir les mèmes sur la prochaine catastrophe sunt formulări propuse; le poți corecta în editor.
- Interfața V3 a fost verificată programatic, inclusiv exportul ZIP, referințele către imagini, etichete și copertă. Nu a fost verificată vizual într-un browser real.
