# Visage Smile – sajt

Statički sajt stomatološke ordinacije Visage Smile (Šabac), spreman za GitHub Pages.

## Struktura

```
index.html            naslovna
karijesabez21.html    program #KarijesaBez21
cenovnik.html         cenovnik
404.html              stranica „nije pronađeno“ (i preusmerenje starih adresa)
robots.txt, sitemap.xml
assets/
  images/             sve fotografije i ilustracije
  fonts/              fontovi (lokalno, bez Google Fonts)
  js/                 skripte sajta (React, animacija zuba)
  favicon-32.png, apple-touch-icon.png, visage-smile-logo.jpg
```

Ukupno 90 fajlova, pa staje u jedno otpremanje preko GitHub sajta (limit je 100).

## Objavljivanje (prvi put)

1. Na GitHubu napravite **prazan** repozitorijum (bez README-a).
2. Raspakujte zip.
3. Otvorite raspakovani folder i **mišem prevucite svih 9 stavki** (8 fajlova + folder `assets`)
   u prozor **Add file → Upload files**. Folder `assets` mora da se prevuče kao folder.
   Ne koristite dugme „choose your files“, jer ono ne može da otpremi folder.
4. Pre nego što kliknete **Commit changes**, proverite da lista sadrži putanje kao
   `assets/images/...` i `assets/js/...`. Ako vidite slike bez `assets/` ispred imena, folder nije prevučen kako treba.
5. **Settings → Pages** → Source: *Deploy from a branch* → grana `main`, folder `/ (root)` → **Save**.
6. Za minut-dva sajt je na `https://<korisnik>.github.io/<repo>/`.

## Kasnije izmene

Pre novog otpremanja obrišite stare fajlove u repozitorijumu (ili otpremite u nov repozitorijum),
da ne ostanu fajlovi iz prethodnih verzija. Fajl `CNAME` (pravi ga GitHub kada upišete domen) ne brišite.

## Sopstveni domen (visagesmile.rs)

1. **Settings → Pages → Custom domain**: `visagesmile.rs` → Save (pre izmene DNS-a).
2. DNS kod registra domena (Stanco):
   - A zapisi za `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME za `www`: `<korisnik>.github.io`
   - MX zapise za email ne dirati.
3. Kada DNS proradi (do 24 h), uključite **Enforce HTTPS**.

## Napomena

Sajt se otvara preko servera (GitHub Pages ili `python3 -m http.server`).
Dvoklik na `index.html` sa diska ne radi, jer pregledač tada blokira učitavanje skripti.
