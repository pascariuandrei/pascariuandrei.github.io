# Portofoliu artistic — Andrei Pascariu

## 1. Publicare pe GitHub Pages
1. Dezarhivează arhiva pe calculator.
2. Deschide repository-ul tău public pe GitHub, fila **Code**.
3. Apasă **Add file → Upload files** și selectează fișierele din arhivă: index.html, style.css, gallery.js, catalog.js, editor.html, editor.js și, opțional, INSTRUCTIUNI.md și .nojekyll. Încarcă fișierele direct în rădăcina repository-ului (nu arhiva ZIP).
4. **Commit changes** în ramura main. În **Settings → Pages**, sursa este deja main / (root). Așteaptă finalizarea deployment-ului și apasă **Visit site**. 
5. Site-ul pornește în franceză; vizitatorul poate selecta EN sau RO.

## 2. Înlocuiește exemplele
Deschide editor.html în Chrome/Edge/Firefox de pe calculator (dublu clic), fără server. Poți folosi și adresa site-ului /editor.html, dar editarea rămâne locală.
- Apasă **Elimină lucrările demo**.
- Trage toate fotografiile în zona de import sau apasă **Import fotografii**; se creează o fișă pentru fiecare fotografie, cu titlul extras din numele fișierului.
- Selectează o fișă în stânga. Completează titlul, seria, anul, dimensiunile în cm, tehnica, tematica, culoarea, disponibilitatea și prețul opțional. Completează traducerile FR/EN/RO; dacă lipsesc, se afișează prima disponibilă (FR, EN, RO). Seria și celelalte câmpuri textuale oferă sugestii din catalog. Folosește același text pentru aceeași categorie în fiecare limbă, pentru a evita serii/filtre duplicate.
- Pentru fotografii suplimentare ale aceleiași lucrări, folosește butonul din fișă, nu importul în masă. Prima fotografie este coperta; poți promova alta.
- Mută lucrarea mai sus/jos pentru ordinea galeriei; prima lucrare cu fotografie va apărea în zona principală.
- În secțiunea de jos completează biografia, expozițiile și datele de contact în 3 limbi. Debifează marcajul demo după înlocuire. Exemplul fictiv trebuie eliminat.
- Salvează ciorna opțional (în browser), dar descarcă întotdeauna catalogul pentru backup.

## 3. Actualizarea site-ului (doar un fișier)
1. Apasă **Descarcă catalog.js**. Browserul poate adăuga (1) la nume dacă există deja un fișier; redenumește-l exact catalog.js.
2. În GitHub, **Code → Add file → Upload files**, încarcă noul catalog.js peste cel vechi, apoi **Commit changes** în main.
3. Înlocuiește și copia locală catalog.js cu fișierul nou (în același folder cu editor.html). La următoarea deschidere vei vedea versiunea salvată. Alternativ, folosește **Import catalog** și selectează ultima copie exportată.
4. După deployment, reîncarcă pagina publică (Ctrl+F5 dacă browserul păstrează o versiune veche).

## 4. Detalii utile
- Toate funcțiile site-ului sunt statice, fără cont, bază de date online, abonamente, API sau biblioteci externe.
- Editorul NU este un sistem de administrare autentificat. Oricine are URL-ul editorului poate deschide o copie locală; nu poate modifica repository-ul fără propriile drepturi GitHub. Nu introduce date private în catalog: fișierul public este accesibil tuturor. 
- Contactul se face prin email (mailto) sau linkuri, nu prin formular care transmite mesaje.
- Fotografiile importate sunt redimensionate la maximum 2000 px pe latura lungă și comprimate în browser, apoi integrate în catalog.js. Originalele rămân intacte; păstrează-le separat. Folosește JPEG/PNG/WebP; HEIC poate să nu fie acceptat de browser.
- Această arhitectură privilegiază actualizarea printr-un singur fișier. Pentru sute de imagini ori fotografii mari, catalogul poate deveni prea greu pentru încărcarea web și pentru vizitatori. Editorul avertizează la 20 MB: atunci convine o migrare la fișiere de imagine separate. 
- Dimensiunile se filtrează după combinația exactă lățime × înălțime. Filtrele se combină între ele (AND), inclusiv căutarea. Schimbarea limbii resetează filtrele. 
- Marcare DEMO: toate cele șase imagini sunt vizualuri abstracte originale generate programatic ca exemple; nu reprezintă lucrări reale ale lui Andrei Pascariu. Numele lucrărilor, detaliile și expoziția sunt fictive. 
- Fișele individuale pot fi distribuite prin URL-ul cu #work=...; apăsarea fotografiei deschide zoom, iar săgețile navighează între fotografii. 
- Păstrează o copie de rezervă a fiecărei versiuni de catalog.js. Nu există servicii cu plată necesare pentru acest site static pe repository public GitHub Pages.
