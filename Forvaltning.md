# Forvaltning av Mattilsynets designsystem

## Grunnleggende arbeidsflyt

Designsystemet forvaltes som et NPM-prosjekt. Vi bruker:

- `npm` for pakkehåndtering
- CSS Modules for å kombinere CSS fra Digdir/designsystemet.no med våre egne tilpasninger
- Storybook for lokal utvikling og testing

Start prosjektet lokalt med: `npm run storybook`

## Branching og pull requests

`next` er hovedbranchen for videreutvikling. Ingenting blir releaset automatisk, men alt legger i `next` blir med på neste relase.

**Når du skal gjøre en endring:**

1. Branch ut fra `next`
2. Gjør endringen
3. Lag pull request tilbake til `next`
4. Bruk `squash and merge` når PR-en merges inn i `next`

## Når noen spør om noe i Slack

Når det kommer spørsmål eller ønsker i `#designsystemet`, bør du ikke starte med løsningen. Start med å forstå behovet.

**Still deg disse spørsmålene:**

1. Bør dette gjøres?
2. Bør dette løses som noe felles i designsystemet?
3. Hvis ja, hvordan bør det løses?

Det kan være nødvendig å undersøke mer før man konkluderer:

- Se på skjermbilder eller eksempler
- Sammenligne med eksisterende komponenter
- Vurdere alternative løsninger
- Snakke med designer
- Sjekke om behovet gjelder én løsning eller flere team

Ikke alt som etterspørres bør inn i designsystemet. Designsystemet bør inneholde felles, gjenbrukbare løsninger.

## Avhengigheter

- Leaflet bruker bevisst `v2-alpha`, ikke oppdater denne med mindre de kommer med v2 uten alpha
- Grunnen er at denne versjonen har bedre DOM-ytelse enn alternativene vi har vurdert.
- Ikke nedgrader eller bytt versjon uten å undersøke konsekvensene først.

## CSS og navngiving av variabler

Vi bruker CSS-variabler både fra designsystemet.no og egne Mattilsynet-variabler.

I koden bruker vi denne konvensjonen:

- Bruk `--ds-` eller `--dsc-` når variabelen kommer fra designsystemet.no
- Bruk `--mtds-` eller `--mtdsc-` når variabelen er laget av oss

Dette gjør det lettere å se hvor en variabel kommer fra.

Når variabler bygges eller eksponeres, mappes navnene slik:

```css
--ds-       blir --mtds-
--ds-size-* blir --mtds-*
--dsc-      blir --mtdsc-
```

## Legge inn illustrasjoner og bilder

**Når du skal legge inn en ny/endre illustrasjon:**

1. Eksporter SVG fra Figma
2. Optimaliser SVG-en i SVGOMG:
   `https://jakearchibald.github.io/svgomg/`
3. Lim SVG-koden inn ny SVG-fil om du legger til, eller eksisterende SVG om du retter en feil
   - Filene ligger i mappen `public/illustrations`
4. Søk etter `id=` i SVG-en
5. Hvis SVG-en inneholder `id=`, si fra til den som har laget illustrasjonen for å få de til å fjerne masker/clipping
6. Oppdater `public/illustrations/index.json`

**Når du skal legge inn nytt bilde:**
1. Legg bilde i `public/docs/bilder`
2. Oppdater `public/docs/bilder/index.json`

## Release

1. Før release, kjør `npm outdated`
   1. Oppdater `package.json` med nye pakker (se notis om Leaflet over)
   2. Oppdater eventuelt `$scheme` i `biome.json` hvis Biome oppdateres
2. Husk å oppdatere versjonsnummeret manuelt i `package.json`.
3. Kjør `npm install` slik at `package-lock.json` oppdateres automatisk
4. Push endringen med commit-melding `chore: update version to X.X.X`
6. Lag PR som merger `next` inn i `main`
7. Ikke bruk `squash and merge`
8. Bruk vanlig merge, altså `create a merge commit` (Dette er viktig for å bevare releasehistorikken riktig.)
9. Når release er gjort, gå til https://github.com/Mattilsynet/design/tags
10. Trykk på siste tag, fyll inn release notes og trykk "Create release"
   - Se eksempel-formatering: https://github.com/Mattilsynet/design/releases/tag/1.0.7
11. Publiser melding om release med release notes i Slack under #designsystemet


## Kotlin

For å understøtte prosjekter som bygger på JVMen, som ikke har tilgang til node. Så publiseres det en kotlin pakke til Clojars. Release workflowen til npm lager en github-hendelse etter at npm-pakken er releaset, som starter release-kotlin-workflowen. 

Drikkevann er ansvarlige for forvaltningen av Kotlin-koden.
