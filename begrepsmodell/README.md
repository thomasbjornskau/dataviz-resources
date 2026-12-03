# Begrepsmodeller

Interaktive begrepsmodeller for SSB, publisert som selvstendige HTML-sider på GitHub Pages. Hver modell presenterer et avgrenset fagvokabular som et nettverk av begreper — med definisjoner, forvirringspar og en 3D-graf som viser avhengigheter mellom begrepene.

Modellene er bygget for onboarding, felles forståelse og kritisk refleksjon over språket vi bruker.

## De tre modellene

### Statistikkproduksjon
Det grunnleggende språket vi bruker om egen produksjon: begreper, mandat, objekt, beskrivelse, data, prosess, produkt, kvalitet, metadata, roller, plattform og fagbegreper. 155 begreper i 12 lag.

- **Live:** https://thomasbjornskau.github.io/dataviz-resources/begrepsmodell/
- **Kilde:** [`index.html`](./index.html)

### Nasjonalregnskapet (NR)
Språket vi bruker i nasjonalregnskapet og de tilstøtende makrostatistikkene — fra ESA-standardene og de institusjonelle sektorene til det praktiske produksjonsapparatet. 117 begreper i 9 lag.

- **Live:** https://thomasbjornskau.github.io/dataviz-resources/begrepsmodell/nr/
- **Forvaltes av:** Seksjon for nasjonalregnskap
- **Kilde:** [`nr/`](./nr/)

### KI/ML
Felles KI-vokabular for hele SSB. Dekker kunstig intelligens og maskinlæring fra klassiske metoder til dagens språkmodeller og agenter, med styringsrammer og kritiske begreper. 110 begreper i 9 lag.

- **Live:** https://thomasbjornskau.github.io/dataviz-resources/begrepsmodell/ki/
- **Forvaltes av:** Seksjon for metoder i statistisk analyse
- **Kilde:** [`ki/`](./ki/)

## Rammeverk og vedlikehold

Statistikkproduksjon-modellen (på rot) har alle data inline i `index.html` — den opprinnelige strukturen før splittingen. Den er fortsatt funksjonell og vedlikeholdes direkte i HTML-filen.

NR- og KI-modellene bruker et splittet rammeverk med separate data-filer og et byggeskript. Hver modell har sin egen `README.md` som beskriver vedlikeholdsflyten. Kort fortalt:

1. Redaktør endrer `data/begreper.json` (eller andre data-filer)
2. Kjører `node build.js`
3. `index.html` oppdateres idempotent — ingen risiko for å rote til koden

Nye modeller bør følge samme mønster: kopier en av undermappene (`nr/` eller `ki/`), bytt ut data-innholdet, og publisér.

## Designprinsipper

Alle tre modellene deler et felles SSB-stilet designsystem — mørkegrønn/blå `#274247`, SSB-grønn `#00824D`, Arial-typografi, 8 px toppstripe, maksbredde 1180 px. Fargelagene bruker Okabe-Ito-paletten for kvalitativ atskillelse som fungerer for alle former for fargeblindhet.

3D-grafen roterer automatisk til ett begrep velges, og zoomer da inn mot det valgte begrepet så det havner sentrert i visningen. Grafen respekterer `prefers-reduced-motion`.

## Historikk og gamle filer

- `index-nr.html` — tidligere NR-plassering på rot. Avløst av `nr/`-mappen. Kan arkiveres eller slettes.
- `v4-index.html` — gammel versjon fra før SSB-designsystemet ble innført. Beholdt som referanse.

## Lisens

Se repoets rot-LICENSE.
