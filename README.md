# Beskrivelse

Denne øvelse er din første opgave i frontend-programmering og har fokus på **HTML, CSS og den grundlæggende arbejdsgang med GitHub**.

Du tager udgangspunkt i et eksisterende projekt til hjemmesiden **Jens Kitchen**. Projektet indeholder allerede HTML- og CSS-filer, som du skal undersøge og arbejde med.

Gennem øvelsen skal du:

- undersøge, hvordan en HTML-side er opbygget
- arbejde med grundlæggende og semantiske HTML-tags
- se, hvordan HTML og CSS forbindes
- undersøge brugen af billeder, links, sektioner og overskrifter
- bruge **GitHub.com** til at oprette dit eget repository
- bruge **GitHub Desktop** til at hente projektet ned på din computer og gemme dine ændringer på GitHub
- arbejde med projektet i **Visual Studio Code**

Formålet er både at styrke din forståelse af grundlæggende HTML og at introducere dig til den arbejdsproces, vi fremover bruger i frontend-programmering.

---

## Fremgangsmåde

### 1. Opret dit eget repository fra projektet

Gå til det udleverede **Jens Kitchen-repository på GitHub.com**.

Vælg:

**Use this template → Create a new repository**

Opret herefter projektet som et nyt repository på **din egen GitHub-konto**.

Du skal ikke arbejde direkte i underviserens repository.

### 2. Clone dit repository med GitHub Desktop

Når dit repository er oprettet:

1. Åbn **GitHub Desktop**.
2. Vælg **File → Clone repository**.
3. Find dit nye Jens Kitchen-repository under dine GitHub-repositories.
4. Vælg, hvor projektet skal gemmes på din computer.
5. Klik på **Clone**.

Du har nu en lokal kopi af dit GitHub-repository på din computer.

### 3. Åbn projektet i Visual Studio Code

Åbn projektmappen i **Visual Studio Code**.

Find blandt andet projektets:

- HTML-fil
- CSS-fil
- billeder og øvrige filer

Du skal bruge disse filer til at undersøge, hvordan Jens Kitchen-websitet er bygget op.

### 4. Undersøg og forstå projektets HTML-kode

> **Bemærk:** Der stod tidligere, at du skulle gennemføre **Exercise 1–6**. Det var en fejl i opgavebeskrivelsen. Der er ikke seks separate øvelser, du mangler at finde.

I denne del af opgaven skal du arbejde med den eksisterende `index.html` og forsøge at forstå, **hvordan Jens Kitchen-websitet er bygget op med HTML**.

Gå systematisk gennem koden, og undersøg blandt andet:

- hvordan HTML-dokumentet er struktureret
- hvordan `<head>` og `<body>` bruges
- hvordan semantiske tags som fx `<header>`, `<main>`, `<section>` og `<footer>` bruges
- hvordan overskrifter og tekstafsnit er struktureret
- hvordan billeder indsættes med `<img>`
- hvordan links oprettes med `<a>`
- hvordan HTML-filen forbindes med CSS-filen

Når du møder HTML-tags eller begreber, du er usikker på, skal du blandt andet bruge **W3Schools** og den angivne litteratur til at undersøge dem.

Forsøg først selv at læse og forstå den eksisterende kode, før du foretager ændringer.

Når du har undersøgt koden, skal du lave følgende to mindre ændringer:

#### Ændring 1 – Ændr sidens titel

Find `<title>`-tagget i `<head>`, og ændr restaurantens navn til et andet navn efter eget valg, fx **Luna Rossa**.

#### Ændring 2 – Udskift et billede og opdatér alt-teksten

Find det eksisterende billede i HTML-koden, og udskift det med et andet relevant billede. Du kan fx finde et gratis billede på [Unsplash](https://unsplash.com/).

Når du har erstattet det gamle billede med et nyt, skal du også ændre billedets `alt`-tekst, så den passer til det nye billede og beskriver billedets indhold på en meningsfuld måde.

### 5. Gem dine ændringer med commits

Når du har lavet en meningsfuld ændring i projektet:

1. Gem dine filer i Visual Studio Code.
2. Gå tilbage til **GitHub Desktop**.
3. Se de ændringer, du har foretaget.
4. Skriv en kort og meningsfuld **commit message**.
5. Vælg **Commit to main**.

En commit gemmer et punkt i projektets historik.

Lav gerne en commit efter hver af de to ændringer.

Eksempler på commit messages:

- `Ændret sidens title`
- `Udskiftet restaurantbillede`
- `Opdateret alt-tekst til nyt billede`

Undgå upræcise beskeder som:

- `ændringer`
- `test`
- `færdig`

### 6. Push dine ændringer til GitHub.com

Efter dine commits skal du vælge:

**Push origin**

i GitHub Desktop.

Dine seneste commits bliver herefter sendt fra din computer til dit repository på **GitHub.com**.

Kontrollér til sidst på GitHub.com, at dine ændringer kan ses i repository'et.

---

## Din grundlæggende arbejdsgang

I denne og kommende opgaver skal du begynde at vænne dig til følgende arbejdsgang:

**GitHub.com → Clone → Visual Studio Code → Ændring → Commit → Push → GitHub.com**

Du behøver ikke kunne huske alle begreberne fra starten. Formålet med de første opgaver er, at arbejdsgangen gradvist bliver en naturlig del af dit arbejde med frontend-programmering.
