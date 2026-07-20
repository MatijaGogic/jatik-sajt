# Jatik Event Centar — sajt

## Struktura foldera
Postavite fajlove ovako pre deployovanja:

```
/
├── index.html
├── galerija.html
├── kontakt.html
├── style.css
├── script.js
├── Glavna slika na početnoj strani.jpg
├── Logotip/
│   └── logotip 1.png
└── Galerija/
    ├── 1.jpg
    ├── 2.jpg
    ├── ...
    └── 17.jpg
```

Svi image path-ovi u kodu su relativni i tačno odgovaraju gornjoj strukturi — samo dodajte svoje fotografije u odgovarajuće foldere.

## Deploy na Vercel
1. Napravite novi repozitorijum (GitHub/GitLab/Bitbucket) i ubacite sve fajlove i foldere iznad.
2. Na [vercel.com](https://vercel.com) → **Add New Project** → povežite repozitorijum.
3. Framework Preset: **Other** (statički sajt, nema build koraka).
4. Deploy — gotovo.

Alternativno, možete prevući ceo folder direktno na Vercel preko `vercel` CLI komande (`vercel deploy`) iz root foldera.

## Napomene
- Sajt je čist HTML/CSS/JS, bez build alata i zavisnosti — radi odmah nakon otvaranja `index.html` lokalno.
- Font: Inter (Google Fonts) sa Avenir/Avenir Next kao sistemskim fallback-om.
- Kontakt forma je trenutno frontend-only (prikazuje poruku o uspehu). Za slanje email-ova, povežite je sa servisom poput Formspree, Resend ili Vercel serverless funkcijom.
- Galerija koristi lagani lightbox napravljen u `script.js` — bez eksternih biblioteka.
