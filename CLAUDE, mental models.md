# CLAUDE.md — Mental Models Opslagsværk

## 1. Projektets formål

Et personligt, statisk opslagsværk over mental models bygget som en lokal HTML-side. Formålet er at have en hurtig, søgbar reference til at træffe bedre beslutninger og tænke klarere — på tværs af forretning (CNM Marketing), personlige beslutninger og problemløsning generelt.

Forsiden fungerer som et **blog-sitemap**: hver mental model er et "blogindlæg" man kan klikke ind på og læse i dybden. Siden skal kunne køre 100% lokalt uden backend.

---

## 2. Filosofisk fundament (definition)

Vi arbejder ud fra **Charlie Munger / Farnam Street-definitionen** af mental models:

> En mental model er en simplificeret repræsentation af hvordan noget i verden fungerer. Ingen enkelt model er komplet — men ved at opbygge et *latticework* (gitterværk) af modeller fra forskellige discipliner (økonomi, psykologi, biologi, fysik, matematik osv.) kan man forstå situationer mere fuldstændigt og undgå systematiske tænkefejl.

Nøgleprincipper der skal afspejles i indholdet:

- **Multidisciplinaritet**: Modeller hentes fra mange fagområder, ikke kun forretning.
- **Latticework**: Den enkelte model er begrænset; styrken ligger i kombinationen.
- **Praktisk anvendelse**: Hver model skal kunne bruges i virkeligheden — ikke bare forstås akademisk.
- **Inversion**: Vi leder også efter *hvordan ting går galt* (ikke kun hvordan de lykkes).
- **Worldly wisdom**: Målet er bedre dømmekraft, ikke teoretisk perfektion.

Dette fundament skal afspejles både i den pinned post og i hvordan hver enkelt model præsenteres.

---

## 3. Teknisk stack

**Valg: Ren HTML + CSS + vanilla JavaScript i én enkelt fil (eller få filer).**

Begrundelse:
- Skal kunne åbnes lokalt via dobbeltklik (`file://`) — ingen server nødvendig.
- Ingen build-step, ingen dependencies.
- Hurtig at redigere direkte i VS Code.
- Nem at hoste senere (GitHub Pages, Netlify, eller egen server) uden ændringer.

**Stak:**
- `index.html` — forside med sitemap/oversigt
- `styles.css` — al styling (eller inline i `<style>` hvis du foretrækker én fil)
- `script.js` — søgning, filtrering, kategorisering
- `models.js` — data-fil med alle mental models som JavaScript-objekt/array

**Anbefalet forenklet struktur:** Alt i én `index.html` med data som et JS-objekt, og "klik ind på en model" er bare en modal eller en ny view i samme side (SPA-agtigt uden framework). Dette gør vedligeholdelse meget lettere når der tilføjes nye modeller.

---

## 4. Informationsarkitektur

### 4.1 Forsiden (sitemap-view)

Layout ovenfra og ned:

1. **Header**: Titel ("Mental Models") + kort tagline.
2. **Søgefelt**: Live-søgning der filtrerer modeller i realtid (søger i navn, teaser, tags, disciplin).
3. **Disciplin-filter**: Chips/knapper til at filtrere på disciplin (kan vælge flere). Dette er det primære navigations-princip på forsiden.
4. **Pinned post**: "Hvorfor skal du bruge mental models" — altid øverst, visuelt fremhævet (fx med pin-ikon, anden baggrundsfarve eller border).
5. **Grid af mental model "blog cards"**: Hver model som et kort med:
   - Navn
   - Disciplin(er) som tag(s)
   - 1-2 linjers teaser

### 4.2 Enkelt model-view

Når man klikker på en model, åbnes en fuld læseside (enten som modal, ny route, eller separat HTML-fil) med følgende struktur:

- **Titel** (modellens navn)
- **Kategori + discipliner** (tags)
- **TL;DR** (2-3 linjer)
- **Forklaring** (hvad er modellen, hvor kommer den fra)
- **Hvordan bruger man den** (konkrete use cases)
- **Eksempler** (gerne fra forskellige domæner)
- **Inversion / faldgruber** (hvor går det galt? hvornår misbruges modellen?)
- **Relaterede modeller** (links til andre modeller i latticework'et)
- **Kilder / læs mere**

### 4.3 Pinned post: "Hvorfor skal du bruge mental models"

Denne skal indeholde:
- **Definition** (Munger/Farnam Street-rammen, se sektion 2)
- **Hvorfor de virker** (latticework-princippet, undgå bias, bedre dømmekraft)
- **Hvordan du bruger opslagsværket** (søg, filtrer, kombiner modeller)
- **Metode for anvendelse**: Når du står med en beslutning — hvordan griber du det an? (fx: identificer domænet → slå relevante modeller op → anvend inversion → tjek for bias)
- **Anbefalet start-sæt** af modeller man bør kende først
- **Princippet om kombination** (ingen model står alene)

---

## 5. Kategorisering

Modellerne kategoriseres potentielt i **to lag** — men **disciplin er det primære og vigtigste lag**, og det skal altid være på plads. Det andet lag (formål/anvendelse) kan tilføjes senere når datasættet vokser og mønstre bliver tydelige.

### 5.1 Primær kategorisering: Disciplin (skal være på plads)

Hver model tilhører én eller flere **discipliner** — altså hvilket fagområde modellen oprindeligt stammer fra eller er hentet fra. Dette afspejler direkte Munger's latticework-princip: styrken ligger i at trække modeller fra mange forskellige fag.

Forslag til disciplin-liste (udvid efter behov når kildematerialet leveres):

- **Økonomi** (fx Opportunity Cost, Comparative Advantage, Supply & Demand)
- **Psykologi** (fx Confirmation Bias, Loss Aversion, Social Proof)
- **Biologi** (fx Evolution, Natural Selection, Ecosystems)
- **Fysik** (fx Inertia, Critical Mass, Thermodynamics)
- **Matematik** (fx Compounding, Power Laws, Bayes' Theorem)
- **Statistik & Sandsynlighed** (fx Regression to the Mean, Base Rates, Expected Value)
- **Ingeniørfag** (fx Redundancy, Margin of Safety, Feedback Loops)
- **Militærstrategi** (fx OODA Loop, Center of Gravity)
- **Filosofi** (fx First Principles, Occam's Razor, Hanlon's Razor)
- **Systemteori** (fx Emergence, Leverage Points)
- **Kemi** (fx Activation Energy, Autocatalysis)
- **Ledelse & Organisation** (fx Parkinson's Law, Peter Principle)

Disciplin er det første man skal kunne filtrere på forsiden, og det primære ordnings-princip. Hvis en model hører til flere discipliner (fx Compounding hører til både Matematik og Økonomi), så tagges den med begge.

### 5.2 Sekundær kategorisering: Formål/anvendelse (kan tilføjes senere)

På et senere tidspunkt kan modellerne *også* tagges efter **hvad de bruges til** — altså den praktiske kontekst snarere end deres oprindelse. Eksempler:

- Beslutningstagning
- Problemløsning
- Tænkefejl & bias
- Strategi & konkurrence
- Læring & viden
- Sandsynlighed & risiko
- Kommunikation & overbevisning

Dette lag implementeres **ikke i første version**. Start med disciplin-kategoriseringen, så vi ser hvordan datasættet udvikler sig og hvilke mønstre der er naturlige. Data-strukturen skal dog allerede nu være forberedt på at kunne rumme dette lag (se sektion 6).

### 5.3 Tags (fri-tekst, til søgning)

Uafhængigt af de to kategoriserings-lag tagges hver model med fri-tekst tags til søgning, fx `beslutning`, `usikkerhed`, `bias`, `forhandling`, `marketing`, `teamledelse` osv.

### 5.4 Filtrering og søgning

På forsiden skal man kunne:
- **Filtrere på disciplin** (primær, synlig som chips/knapper — multi-select)
- **Søge fri-tekst** (matcher på navn, teaser, tags, disciplin, og senere: formål/anvendelse)

Når det sekundære lag (formål) tilføjes, skal det kunne aktiveres som et ekstra filter uden at forstyrre disciplin-navigationen.

---

## 6. Data-struktur

Hver mental model som JavaScript-objekt. **Disciplin er det obligatoriske kategoriseringsfelt**; `purpose` er forberedt men kan stå tomt i første version.

```js
{
  id: "first-principles",
  name: "First Principles Thinking",
  disciplines: ["Filosofi", "Fysik"],  // PRIMÆR — skal udfyldes
  purpose: [],                          // SEKUNDÆR — kan stå tom i v1
  tags: ["innovation", "problemløsning", "antagelser"],
  teaser: "Bryd problemet ned til dets mest fundamentale sandheder, og byg opad derfra.",
  tldr: "...",
  explanation: "...",
  howToUse: "...",
  examples: ["...", "..."],
  pitfalls: "...",
  related: ["inversion", "occams-razor"],
  sources: [
    { title: "...", url: "..." }
  ],
  pinned: false
}
```

Den pinned post har samme struktur men med `pinned: true` og en lidt anden visuel præsentation.

---

## 7. Funktionalitet

### Skal have:
- **Live-søgning** (filtrerer kort i realtid mens man taster; matcher navn, teaser, tags, disciplin)
- **Disciplin-filter** (primært filter — multi-select chips, altid synlig øverst)
- **Klik ind på model** → fuld læse-view
- **Pinned post altid øverst** (uanset filter/søgning — medmindre man specifikt filtrerer den væk)
- **Relaterede modeller** som klikbare links i fuld-view
- **Tilbage til forsiden** fra model-view
- **Responsivt design** (skal virke på laptop og mobil)

### Kan tilføjes senere:
- **Formål/anvendelses-filter** (sekundært lag — se sektion 5.2)
- Dark mode toggle
- Favoritter / bookmarks (localStorage)
- "Tilfældig model"-knap
- Print-venlig visning af enkelt model
- Eksport til PDF

---

## 8. Design og UX

**Stil**: Ren, læsbar, premium — inspireret af Farnam Street / Stripe Press / gode læse-sites.

- **Typografi**: God serif til brødtekst (fx Charter, Georgia, eller self-hosted), sans-serif til UI.
- **Palet**: Neutral baggrund (off-white eller mørk hvis dark mode), én accentfarve.
- **Whitespace**: Generøst. Dette er et læse-værktøj, ikke et dashboard.
- **Kortenes hierarki**: Navn stort og tydeligt, teaser sekundær, tags små og neutrale.
- **Læse-view**: Max bredde ~680px på tekst, stor line-height (1.6-1.7).
- **Ingen distraherende animationer** — kun subtile hover-states og smooth transitions.

---

## 9. Indholdsflow — hvordan modeller tilføjes

1. Brugeren (Nikolai) leverer kildemateriale om mental models (kan være ren tekst, PDF, links osv.).
2. Claude Code læser materialet og uddrager hver enkelt model.
3. For hver model genereres et dataobjekt efter skemaet i sektion 6.
4. Objekterne tilføjes til `models.js` (eller data-arrayet i `index.html`).
5. Siden opdateres automatisk — ingen manuel HTML-skrivning pr. model.

**Vigtigt**: Hvis en model allerede findes i datasættet, skal den flettes/opdateres frem for at duplikeres.

---

## 10. Mappestruktur (forslag)

```
mental-models/
├── CLAUDE.md           (denne fil)
├── index.html          (forside + evt. hele app'en)
├── styles.css          (hvis separat fra index.html)
├── script.js           (søgning, filtrering, routing)
├── models.js           (data — alle mental models)
└── README.md           (kort intro hvis projektet deles)
```

---

## 11. Instruktioner til Claude Code

Når du (Claude Code) arbejder i dette projekt:

1. **Læs denne CLAUDE.md først**, hver gang du starter en ny opgave.
2. **Respekter den filosofiske ramme** (Munger/Farnam Street) i al tekstproduktion om mental models. Modellerne skal præsenteres som praktiske tænkeværktøjer, ikke akademiske koncepter.
3. **Skriv teksten på dansk** (konsistent sprog gennem hele siden). Fagtermer på engelsk er ok når det er konventionen (fx "First Principles", "Opportunity Cost") — men forklaringen er på dansk.
4. **Tonen**: Klar, direkte, uden fyldord. Som en dygtig ven der forklarer et koncept — ikke en lærebog.
5. **Ingen frameworks** uden eksplicit godkendelse. Vanilla JS, HTML, CSS.
6. **Tilgængelighed**: Semantisk HTML, tastaturnavigerbart, rimelig kontrast.
7. **Ved tvivl om en model** (er det samme som en anden model? er kilden troværdig?) — spørg før du tilføjer den.
8. **Commit-disciplin**: Én logisk ændring pr. commit. Fx "Tilføj 10 modeller fra kilde X" eller "Implementér søgefunktion".
9. **Test lokalt** ved at åbne `index.html` direkte i browseren før du rapporterer færdig.

---

## 12. Succes-kriterier

Projektet er færdigt (første version) når:

- [ ] `index.html` åbner direkte i browseren uden server.
- [ ] Pinned post "Hvorfor skal du bruge mental models" er skrevet og vises øverst.
- [ ] Mindst 20 mental models er tilføjet og korrekt kategoriseret.
- [ ] Søgefeltet filtrerer live på alle felter.
- [ ] Kategori- og disciplin-filtre virker (kombineret med søgning).
- [ ] Hver model kan åbnes i fuld læse-view med alle sektioner udfyldt.
- [ ] Siden er læsbar og brugbar på både desktop og mobil.
- [ ] Ingen JavaScript-fejl i konsollen.

---

## 13. Næste skridt

1. Nikolai leverer kildemateriale (bøger, artikler, lister).
2. Claude Code stilladserer `index.html` med layout, pinned post, tom data-struktur og al UI-logik (søgning/filter).
3. Modeller tilføjes iterativt fra kildematerialet.
4. Iteration på design og UX baseret på brug.
