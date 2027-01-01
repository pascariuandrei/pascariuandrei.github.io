# Portofoliu Andrei Pascariu — versiunea 2 (fotografii separate)

## Prima actualizare (o singură dată)
1. Dezarhivează pachetul într-un folder nou. Păstrează arhiva/copia originală pentru backup.
2. Deschide index.html în Chrome sau Edge: verifică portofoliul și lucrările.
3. În GitHub, repository → Code → Add file → Upload files.
4. Trage din folderul dezarhivat **fișierele** catalog.js, editor.html, index.html, style.css, gallery.js și **folderul images** (întreg, nu doar conținutul folderului). Confirmă că lista GitHub arată căile images/… . Nu încărca arhiva ZIP în GitHub. Dacă e nevoie, folosește GitHub Desktop (clonează repo, copiază fișierele și folderul în el, Commit to main, Push origin).
5. Commit changes în ramura main. Nu trebuie să ștergi manual vechiul catalog.js; va fi înlocuit. Vechiul editor.js poate rămâne, dar nu mai este utilizat.
6. După publicare verifică Settings → Pages → Visit site (Ctrl+F5 pentru reîmprospătare).

## Adăugarea sau modificarea lucrărilor
1. Deschide editor.html în Chrome sau Edge, de pe calculator.
2. Apasă **Import folder portofoliu** și selectează folderul complet care conține catalog.js și images. Browserul poate cere confirmarea accesului la fișiere. Editorul citește fișierele local, nu transmite fotografiile nicăieri.
3. Editează lucrările ca înainte. Import fotografii pentru lucrări noi, iar în fișa unei lucrări poți adăuga mai multe imagini. Completează FR/EN/RO.
4. Apasă **Export ZIP (catalog + fotografii)**.
5. Dezarhivează actualizare_portofoliu.zip. Copiază noul catalog.js și folderul images în folderul tău local de portofoliu, înlocuind catalog.js. Păstrează în același folder editor.html, index.html, style.css și gallery.js.
6. În GitHub, Code → Add file → Upload files: trage noul catalog.js și folderul images din arhiva dezarhivată. Verifică să fie în rădăcina repository-ului (images/… nu nume-folder/images/…). Commit changes.
7. La următoarea sesiune, selectează din nou folderul local actualizat prin Import folder portofoliu.

## Note
- Editorul funcționează offline, inclusiv fără rețea. Nu cere cont/API/token și nu are biblioteci externe. Ciorna opțională se salvează local în browser; exportul ZIP este copia de rezervă mai sigură.
- Poți importa vechiul catalog cu fotografii integrate prin Import catalog vechi.
- Fotografiile existente au fost extrase identic din Base64 (fără recomprimare); fotografiile noi sunt redimensionate ca înainte, până la 2000 px, WebP.
- Fișierele de imagine au nume stabile calculate după conținut; publicarea repetată nu schimbă numele celor nemodificate. Exportul include toate imaginile actuale. Ștergerea unei lucrări din editor o scoate din galerie, dar copiile vechi din repository pot rămâne: șterge manual fișierele neutilizate dacă dorești să nu mai fie accesibile la URL-ul lor curent; istoricul Git public poate păstra versiunile precedente.
- Catalogul păstrează datele furnizate, inclusiv profilul și marcajele demo dacă există; verifică datele înainte de publicare.
- Dacă site-ul a fost modificat separat după versiunea inițială, păstrează propriile modificări de index.html, style.css și gallery.js. Aceste fișiere din pachet provin din versiunea inițială furnizată. Noul catalog este compatibil cu galeria inițială.
