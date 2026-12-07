# ZONE GROUP — faqja kryesore e grupit

Ridizajn i plotë i `zonegroup-ks.com`. HTML, CSS dhe JavaScript të thjeshtë.
Pa mjete ndërtimi, pa varësi, pa pagesa mujore. Hapeni `index.html` me dy
klikime për ta parë.

Për ta provuar përmes HTTP, nisni këtë komandë brenda dosjes së projektit:

```bash
python3 -m http.server 8000
```

Pastaj hapni <http://localhost:8000>. Faqja është statike dhe nuk kërkon
instalim paketash ose hap ndërtimi.

E gjithë përmbajtja që sheh vizitori është në shqip. Kodi, emrat e
variablave dhe komentet teknike janë në anglisht — si te faqet e degëve.

---

## Skedarët

| Skedari | Çfarë është | E redaktoni? |
|---|---|---|
| `data.js` | Kompanitë, kategoritë, fazat, shifrat, kontakti | **Po — gjithçka është këtu** |
| `index.html` | Struktura e faqes | Rrallë |
| `style.css` | Sistemi vizual i faqes | Vetëm për pamjen |
| `app.js` | Ndërton faqen nga `data.js` | Jo |
| `CNAME` | Domeni për GitHub Pages | Jo |

**Rregull i vetëm i rëndësishëm: teksti nuk shkruhet në `index.html`.**
Gjithçka që lexohet vjen nga `data.js`. Nëse ndryshoni një emër kompanie
atje, ai ndryshon njëkohësisht te mega-menyja, sirtari, regjistri i
kompanive, miksi i projektit, cikli dhe fundfaqja.

Përjashtim i vetëm: lista e kompanive te **fundfaqja** është e shkruar
drejtpërdrejt në `index.html`. Kjo është me qëllim — motorët e kërkimit
dhe shfletuesit pa JavaScript duhet t'i shohin të katërmbëdhjetë lidhjet.
Nëse shtoni ose hiqni një kompani, përditësojeni edhe atje.

---

## Koncepti

**Faqja është një fletë vizatimi teknik.**

Korniza me vijë flokëzuese, shenjat në qoshe, referenca vertikale në të
majtë dhe blloku i titullit në fund vijnë nga vizatimi teknik — artefakti
që të katërmbëdhjetë kompanitë e prodhojnë dhe e lexojnë çdo ditë. Kjo e
ndan prindin nga çdo faqe holdingu me shabllon.

---

## Ngjyrat

### Prindi është metal, jo ngjyrë

```css
--steel: #C4BEB2;   /* metal i furçuar */
```

Zgjedhja është e qëllimshme. Patina e bakrit (nuanca 176) e versionit të
vjetër binte pikërisht mbi Building Systems `#4CB5A7` dhe Sanitary
`#27BFC4` — prindi dukej si degë e pesëmbëdhjetë. Metali i furçuar është
i pangopur, prandaj nuk konkurron me asnjë nga të katërmbëdhjetat dhe
qëndron dukshëm **mbi** ekosistemin.

### Degët janë të dhëna, jo temë

Të katërmbëdhjetë ngjyrat janë marrë nga `--primary` i secilës faqe dege,
jo të supozuara:

| Kompania | Ngjyra |
|---|---|
| Engineering & Construction | `#C78157` |
| Electrical & Energy | `#F2C14E` |
| Building Systems | `#4CB5A7` |
| Zone Sanitary Systems | `#27BFC4` |
| Elevators | `#6F9FBC` |
| IT & Telecom | `#4F78E8` |
| Smart & Automation | `#876CFF` |
| Software & Development | `#B7F34A` |
| Security | `#2FB0D4` |
| Fire & Safety | `#E55353` |
| Facility Management | `#7FA46D` |
| Investments & Consulting | `#43856E` |
| Trading & Distribution | `#5E80BC` |
| Real Estate | `#F6C56B` |

Ngjyra e degës shfaqet vetëm kur një kompani, sistem ose disiplinë po
theksohet — kurrë si dekor. Prandaj lexohet si informacion.

Për tekst të vogël ngjyra ndriçohet pak me `color-mix`, që të kalojë
pragun e kontrastit. Pikat, vijat dhe kufijtë mbajnë ngjyrën e saktë të
markës.

---

## Tipografia

| Roli | Fonti | Pse |
|---|---|---|
| Titujt | **Archivo** (gjerësi e ndryshueshme) | Tipografi sinjalistike, inxhinierike. Përdoret në gjerësi 104–112%. |
| Teksti | **Outfit** | Lidhja me familjen — e përdorin 12 nga 14 degët. |
| Të dhënat | **DM Mono** | Referencat, numrat, etiketat teknike. |

Të tria i mbajnë saktë **ë** dhe **ç**, me shkronjë të madhe dhe të vogël.

Prindi nuk përdor më Newsreader. Titulli serif e bënte faqen të dukej
redaksionale; kjo është faqe inxhinierie.

---

## Si të ndryshoni gjërat

### Të dhënat e kontaktit
Krye e `data.js`, blloku `CONTACT`.

### Një kompani
Blloku `COMPANIES`. Fushat:

```js
{
  id:        "electrical",              // përdoret nga fazat e projektit
  name:      "Zone Group Electrical & Energy",   // emri zyrtar i plotë
  shortName: "Electrical & Energy",     // si shfaqet te kartelat
  field:     "Elektrike dhe energji",   // etiketa e vogël mbi emër
  url:       "https://electrical-energy.zonegroup-ks.com",
  color:     "#F2C14E",                 // nga faqja e vet e kompanisë
  cat:       "ndertim",                 // id nga CATEGORIES
  desc:      "…",                       // një ose dy fjali
  services:  ["…"]                      // katër të parat dalin si etiketa
}
```

Prefiksi mbi emrin llogaritet vetvetiu: `name` minus `shortName`. Prandaj
Sanitary shfaqet si **Zone / Sanitary Systems** e jo *Zone Group*, sepse
emri i saj zyrtar është *Zone Sanitary Systems*.


### Shifrat
Blloku `STATS`.

```js
{ value: "14", label: "kompani të specializuara", verified: true }
```

Në këtë bllok publikohen vetëm shifrat e konfirmuara.


### Dy mospërputhje emrash për t'u konfirmuar

- **Software.** Faqja e vjetër e prindit e quan *Software Development*;
  `<title>` i degës thotë *Zone Software & Development*; komenti brenda
  `content.js` thotë *ZONE GROUP SOFTWARE & DEVELOPMENT*. Këtu është
  përdorur **Zone Group Software & Development**. Zgjidhni njërin dhe
  bëjeni të njëjtë kudo.
- **Sanitary.** Faqja e degës thotë *Zone Sanitary Systems*, kurse teksti
  brenda saj thotë *Zone Group Sanitary Systems*. Këtu është përdorur
  **Zone Sanitary Systems**, sipas titullit zyrtar.

---

## Qasshmëria

- Çdo tekst kalon pragun **WCAG AA** (4.5:1). Vlera më e ulët në faqe
  është 4.54:1.
- Fokusi i tastierës është i dukshëm kudo, me kontur metalik.
- Filtrat dhe fazat janë butona të vërtetë me `aria-pressed`,
  funksionojnë me tastierë dhe tregojnë gjendjen e zgjedhur.
- Titujt janë hierarkikë: një `h1`, pastaj `h2` për secilin seksion.
- `prefers-reduced-motion` shfaq menjëherë përmbajtjen dhe zvogëlon
  lëvizjet e ndërfaqes.

---

## Performanca

- Katër skedarë të faqes: HTML, CSS dhe dy skedarë JavaScript.
  Zero varësi, zero korniza.
- Fontet ngarkohen me `preconnect` dhe `display=swap`.
- Rrjetë sigurie: pas 3.5 sekondash çdo element i mbetur i fshehur
  shfaqet, që faqja të mos mbetet bosh nëse `IntersectionObserver`
  dështon.

---

## Vendosja online

1. Ngarkoni `index.html`, `style.css`, `data.js`, `app.js` dhe `CNAME`
   në depon publike të GitHub.
2. **Settings → Pages**, burimi `Deploy from a branch`, dega `main`,
   dosja `/ (root)`.
3. Drejtoni `zonegroup-ks.com` te GitHub sipas
   <https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site>
4. Te **Settings → Pages** shënoni domenin dhe aktivizoni
   **Enforce HTTPS**.

Nën-domenet e degëve nuk preken. Ato mbeten ashtu siç janë.

---

## Shënime për mirëmbajtësin

**Mos e ktheni tekstin në `index.html`.** Numrat te seksioni 04 dhe te
cikli llogariten nga `data.js`. Nëse dikush i shkruan me dorë në HTML,
ata do të bëhen të pasaktë me redaktimin e parë dhe askush nuk do ta
vërejë.

**Kartela mbyllëse e regjistrit** nuk ka `data-cat`, prandaj filtrat e
lënë gjithnjë të dukshme. Kjo e mban rrjetën pa vrimë kur kompanitë janë
katërmbëdhjetë — numër që nuk pjesëtohet me tre.

## Gjuhët (SQ / EN) dhe navigimi i grupit

Shqipja mbetet gjuha kryesore; anglishtja është e integruar dhe nuk kërkon asnjë konfigurim, shërbim apo hap ndërtimi.

- **Ndërprerësi SQ / EN** ndodhet në kokën e faqes (në celular pranë butonit të menysë) dhe në fund të faqes. Versioni anglisht hapet edhe drejtpërdrejt: `https://zonegroup-ks.com/?lang=en`.
- **Zgjedhja ruhet kudo:** në adresë (`?lang=en`), në një cookie të përbashkët për të gjitha faqet `*.zonegroup-ks.com` dhe në localStorage. Çdo lidhje drejt një kompanie të grupit e mbart gjuhën, kështu vizitori vazhdon në të njëjtën gjuhë nga një faqe në tjetrën.
- **`i18n/en.js`** është fjalori anglisht i kësaj faqeje (teksti i saktë shqip → anglisht). Kur ndryshoni ose shtoni tekst në `index.html` ose `data.js`, përditësoni të njëjtën fjali edhe aty; çdo tekst që mungon mbetet shqip në versionin anglisht.
- **`zg/`** përmban skedarët e përbashkët të ZONE GROUP (`zg-i18n.js` motori i gjuhës, `zg-nav.js` shiriti i grupit në faqet e kompanive, `zg.css`). Janë identikë në të 15 repot; nëse i ndryshoni ndonjëherë, kopjoni të njëjtët skedarë në çdo repo. Kjo faqe nuk e ngarkon `zg-nav.js`, sepse mega-menyja e saj i liston tashmë të 14 kompanitë.

## Licenca

Copyright © 2026 Zone Group. Të gjitha të drejtat e rezervuara.

Ky nuk është projekt me burim të hapur. Ndalohet kopjimi, ndryshimi,
rishpërndarja ose ripërdorimi i kodit, teksteve, imazheve dhe dizajnit
të kësaj faqeje, tërësisht ose pjesërisht, pa leje me shkrim nga Zone Group.
Kushtet e plota janë në skedarin [`LICENSE`](LICENSE).

Për leje, shkruani në info@zonegroup-ks.com.

**English:** All rights reserved. The code, text, images and design may
not be copied, modified, redistributed or reused without written
permission from Zone Group. See [`LICENSE`](LICENSE).
