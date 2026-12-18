# Mérőóra napló – ingyenes iPhone PWA

## Mit tud?
- Több cím és címenként több mérőóra kezelése
- Villany, gáz, hideg/meleg víz és egyéb mérők
- Dátumos mérőállás-rögzítés
- Az utolsó két mérés közötti fogyasztás automatikus számítása
- Mérések törlése, JSON biztonsági mentés és visszatöltés
- Helyi tárolás; a napló nem küld adatot szerverre
- Service worker az alkalmazásfájlok offline gyorsítótárazásához

## Fontos
Az iPhone-ra telepíthető PWA-hoz HTTPS-en elérhető webcím szükséges. A fájlok önmagukban, ZIP-ből kibontva még nem telepíthetők közvetlenül a Kezdőképernyőre. Először ingyenes tárhelyre kell feltölteni őket (például GitHub Pages vagy Cloudflare Pages), utána iPhone-on Safari > Megosztás > Főképernyőhöz adás.

A valódi iOS Kezdőképernyő-widget nem része ennek a webes változatnak.
Az adatok az adott iPhone/Safari webalkalmazás tárhelyén maradnak. Böngészőadatok törlése vagy az alkalmazás eltávolítása adatvesztést okozhat, ezért használd a Mentés letöltése funkciót.

## Fájlok
- index.html – maga az alkalmazás
- manifest.webmanifest – telepítési beállítások
- sw.js – offline gyorsítótár
- icon-192.png és icon-512.png – alkalmazásikonok
