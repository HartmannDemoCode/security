# Afhængigheder, opdateringer og sikker opsætning

Status: I gang med undersøgelse af FOG-containerens bruger. Afhængigheder, opdateringer og en afprøvet ændring af opsætningen er endnu ikke dokumenteret her.

Her samler jeg mine faglige noter og afprøvninger. [Planen](../forloeb/02-afhaengigheder.md) og [vurderingen af materialet](../ressourcer/afhaengigheder.md) ligger hver for sig.

## Hvor hører det til i OWASP?

Min undersøgelse af afhængigheder og opdateringer tager udgangspunkt i [A03:2025 – Software Supply Chain Failures](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/). Kategorien omfatter blandt andet sårbare tredjepartskomponenter og problemer i måden, software bygges, distribueres og opdateres på.

Jeg undersøger også [A02:2025 – Security Misconfiguration](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/). Jeg bruger samme lokale case til at skelne mellem en sårbar komponent og en usikker indstilling.

## PHP2Shell

[PHP Foundation beskriver](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/) to fejl i PHP-runtime'ens hukommelses- og fejlhåndtering, CVE-2026-109618 og CVE-2026-109619. Under de rette betingelser kan en angriber uden login få kørt kode på serveren.

Sagen viser, at jeg også skal undersøge runtime-opdateringer. En opdatering af applikationens biblioteker opdaterer ikke automatisk en PHP-installation, som hostingudbyderen eller serverens pakkehåndtering leverer.

Min gennemgang af sagen og opdateringsvejen:

## Dependabots funktioner

- [Alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts) gør opmærksom på kendte sårbarheder i registrerede afhængigheder.
- [Security updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates) forsøger at oprette PR'er med rettelser til sårbare afhængigheder.
- [Version updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates) opretter opdaterings-PR'er, også når der ikke er en kendt sårbarhed.

En PR skal stadig vurderes, testes og sættes i drift. En scanning uden advarsler er ikke en garanti mod ukendte sårbarheder eller nye ondsindede ændringer.

## Hvordan kommer en angriber ind gennem en afhængighed?

Det afhænger af, hvor pakken kører.

**1. På serveren (backend).** I miseOS er det Java-bibliotekerne: Javalin, Jackson, Nimbus og `jbcrypt`. Angriberen sender en helt almindelig request til API'et, hvor en del af inputtet når frem til den sårbare kode i biblioteket. Min kode skal bare sende inputtet videre, og det gør den hele tiden, fx når Jackson læser en request-body, eller når Nimbus læser et token. Resultatet kan være kode, der kører på serveren, eller data, der lækker. [Java4Shell](java4shell.md) virker på samme måde, bare et lag længere nede: Det er Java-runtime'en, der dekoder Base64 fra fx en header, før brugeren er logget ind.

**2. I brugerens browser (frontend).** I miseOS er det npm-pakkerne i miseOS-web. Efter `npm run build` bliver de til statiske JavaScript-filer, som dropletten bare sender ud. Angriberen kommer ikke ind på dropletten den vej. Angrebet rammer brugerne:
1. En sårbar pakke, fx et gammelt bibliotek til at vise HTML eller markdown, giver et XSS-hul. Angriberen lægger ondsindet indhold et sted, hvor en anden bruger ser det, fx i et retforslag.
2. Scriptet kører i den brugers browser og læser JWT'en fra `localStorage`.
3. Angriberen bruger tokenet mod API'et som den bruger. Er det en head chef, har angriberen head chef-rettigheder i op til 30 minutter.

Adgangen går altså gennem brugeren til API'et, ikke direkte ind på serveren.

**3. Når jeg bygger (min maskine eller CI).** Det er den ondsindede variant, ikke en sårbar pakke. Et `postinstall`-script kører ved `npm install` og har adgang til det, min maskine eller GitHub Actions har adgang til: SSH-nøgler, `SECRET_KEY` i GitHub Secrets og adgang til at deploye. Her kan en angriber faktisk komme ind på dropletten, fordi koden stjæler de nøgler, jeg selv deployer med.

### WebGoats lektion om sårbare komponenter

Lektionen har to dele, der svarer til vej 1 og 2:

- **Gammelt jQuery UI (browseren):** Den samme dialogboks vises med en gammel og en ny version af biblioteket. Med den gamle version bliver tekst, som en bruger kan styre, kørt som script. Med den nye bliver den vist som tekst. Koden er den samme. Kun bibliotekets version afgør, om der er et XSS-hul.
- **XStream (serveren):** Et endpoint tager XML imod og lader et gammelt XML-bibliotek lave det om til Java-objekter. Den gamle version lader inputtet bestemme, hvilke objekter der oprettes, og det kan få serveren til at køre en kommando. Inputtet når frem til biblioteket, før min kode har gjort noget.

Den første er relevant for miseOS-web og `localStorage`. Den anden er relevant for mine Java-biblioteker, fx Jackson, der læser alle bodies.

### Tre spørgsmål til hver advarsel

Når `npm audit` eller Dependabot melder noget, stiller jeg de spørgsmål, en angriber ville stille:
1. **Hvor kører pakken?** På serveren, i browseren eller kun under build?
2. **Kan input fra en angriber nå frem til den sårbare funktion?**
3. **Hvad får angriberen ud af det?** Kode på serveren, en brugers token eller mine deploy-nøgler?

De fleste npm-advarsler i en React-frontend ender med "kører kun under build" eller "funktionen bliver ikke brugt". Det er også et resultat, der er værd at dokumentere.

## Mit projekt og dets afhængigheder

Projekt, stack, direkte og indirekte afhængigheder og den runtime, der bruges.

### miseOS: de direkte afhængigheder, der betyder mest

Fra `pom.xml` (commit `8162c94`).

| Afhængighed | Version | Hvorfor den er vigtig |
| --- | --- | --- |
| `org.mindrot:jbcrypt` | 0.4 | Hasher alle adgangskoder. Fra 2015 og bliver ikke vedligeholdt. |
| Nimbus JOSE+JWT | 10.7 | Al validering af tokens hviler på den. |
| Javalin | 7.0.1 | Webserver, routes, roller og CORS. |
| `javalin-rendering` | 6.5.0 | Er på en anden hovedversion end Javalin. Skal tjekkes. |
| Jackson | 2.21.1 | Læser alle request-bodies. |

### Sådan tjekker jeg afhængighederne

**Frontend (miseOS-web)**
- `npm audit` læser `package-lock.json` og melder kendte sårbarheder i alle pakker.
- `npm audit --omit=dev` viser kun det, der kommer med til brugerne. Værktøjer til udvikling og build kommer ikke med i `dist/`.

**Backend (miseOS)**
- `mvn dependency:list` giver alle pakker, også dem, der kommer med indirekte. De står ikke i `pom.xml`, fx Jetty, som Javalin trækker med ind.
- Listen slår jeg op i [OSV](https://osv.dev), eller jeg kører OWASP Dependency-Check eller `osv-scanner`.

For hver advarsel stiller jeg [de tre spørgsmål](#tre-spørgsmål-til-hver-advarsel) og noterer, om miseOS bruger den sårbare funktion.

Det vil jeg gøre:
- [ ] Slå Dependabot til for Maven og npm.
- [ ] Køre tjekket før og efter hver opdatering og gemme resultatet.

### Idé: jbcrypt som gennemgående eksempel

Idé, ikke afprøvet. `jbcrypt` er biblioteket, der beskytter alle adgangskoder. Der er ikke et åbent CVE, men jeg kan gennemføre hele arbejdsgangen på det: vurdere risikoen, vælge et vedligeholdt alternativ, sikre at de eksisterende hashes stadig virker, teste og sætte det i drift. Samtidig binder det A03 sammen med mit [A07-arbejde](authentication.md).

Det ved jeg om svaghederne:
- **Det kendte CVE er rettet i 0.4.** CVE-2015-0886 var et integer overflow i versioner før 0.4, hvor den højeste cost gav næsten ingen runder. miseOS bruger cost 12 og version 0.4, så det rammer ikke. Hvis en scanner alligevel melder det for 0.4, er det en falsk positiv.
- **Ingen vedligeholdelse.** Der kommer ingen rettelser, hvis der bliver fundet en ny fejl. Det er den egentlige risiko.
- **Kun de første 72 bytes tæller.** Sådan virker bcrypt. Resten af en længere adgangskode bliver ignoreret uden besked. `æ`, `ø` og `å` fylder 2 bytes hver i UTF-8, så grænsen kan nås med færre tegn.
- **Kun `$2a$`-formatet.** 0.4 kender ikke de nyere varianter `$2b$` og `$2y$`. Det betyder noget, når jeg skifter bibliotek.

Mulige alternativer, der skal vurderes:
- `at.favre.lib:bcrypt`: vedligeholdt, kan læse `$2a$`, `$2b$` og `$2y$` og har en eksplicit indstilling for adgangskoder over 72 bytes.
- Spring Security Crypto (`BCryptPasswordEncoder`): veldokumenteret, men trækker Spring med ind.
- Password4j: understøtter både bcrypt og Argon2id.

Mine eksisterende hashes har formatet `$2a$12$...`, så de alternativer, der kan læse `$2a$`, kan bruges uden at nulstille adgangskoder. Vil jeg på sigt skifte til Argon2id, kan jeg hashe adgangskoden igen ved næste vellykkede login.

Det vil jeg gøre:
- [ ] Beslutte en maksimumslængde for adgangskoder (fx 64 tegn, men højst 72 bytes) eller vælge et bibliotek, der håndterer det.
- [ ] Skifte bibliotek i en gren, skrive en test der logger ind med en gammel `$2a$12$`-hash, og først derefter sætte det i drift.

### Idéer til beskyttelse og vedligehold af miseOS

Idéer, ikke afprøvet. Jeg kan sjældent vise et angreb i den her kategori, så min vinkel er arbejdsgangen, og den kan jeg måle før og efter:

> Find afhængigheder → få advarsler → vurder → test → sæt i drift → kontrollér den kørende version

Muligt spørgsmål til problemformuleringen: *Hvordan kan en enkelt udvikler holde miseOS' afhængigheder sikre, og hvor lang tid går der, fra en rettelse bliver udgivet, til den kører i produktion?*

**Forebygge**
- Committe `package-lock.json` og bruge `npm ci` i CI i stedet for `npm install`, så kun godkendte versioner bliver installeret.
- Køre npm med `--ignore-scripts` i CI, hvor det kan lade sig gøre. Det stopper vejen gennem `postinstall`-scripts.
- Låse GitHub Actions til et commit-SHA i stedet for fx `@v4` og give workflowet minimale rettigheder (`permissions: contents: read`).
- Låse Docker-base-imaget til en bestemt version.
- Tilføje en Content-Security-Policy i miseOS-web. JWT'en ligger i `localStorage`, så kode fra en kompromitteret npm-pakke kan læse den uden et XSS-hul.

**Opdage**
- Dependabot til Maven, npm, GitHub Actions og Docker.
- Dependency-Check eller `osv-scanner` i CI, så buildet fejler ved alvorlige fund.
- En SBOM, fx med CycloneDX-pluginet til Maven, så jeg ved præcis, hvad der kører.

**Vedligeholde**
- En fast rutine, fx at jeg hver uge gennemgår åbne Dependabot-PR'er og for hver advarsel skriver én linje: Bruger miseOS den sårbare funktion?
- Testene kører på hver PR, så jeg tør opdatere.
- Kontrollere, hvilken version der faktisk kører på dropletten.

**Demo af mekanismen (kun lokalt)**
- En lille lokal npm-pakke med et `postinstall`-script, der kun skriver en fil, installeret i en tom testmappe. Den viser, at kode i en afhængighed kører, uden at jeg kalder den.

Det, jeg kan måle: antal kendte sårbarheder før og efter, én Dependabot-PR fulgt helt igennem og tiden fra advarsel til drift.

## Udkast til konfiguration

Skriv konfiguration og nødvendige GitHub-indstillinger her. Notér, hvad der er et udkast, og hvad der faktisk er afprøvet.

## Min afprøvning af en opdatering

Afhængighed, version før og efter, begrundelse, relevante advisories, tests og resultat.

## Min afprøvning af en fejlkonfiguration

Miljø, indstilling, request og konsekvens før ændringen. Derefter den nye indstilling og resultatet af samme request. Notér, om fejlen blev rettet gennem konfiguration, opdatering eller begge dele.

### Undersøgelse af min FOG-container

Efter en øvelse i path traversal prøvede jeg at finde samme type hul i min egen Java-applikation, FOG. Jeg fandt ikke et hul i mine forsøg, men undersøgelsen fik mig til at se på containerens rettigheder. Jeg kørte:

```sh
docker inspect fog --format '{{json .Mounts}}'
docker exec fog id
```

Mount-listen var `[]`, og `id` viste blandt andet `uid=0(root) gid=0(root)`. Det viser, at containeren ikke havde registrerede mounts ved kontrollen, og at den nye proces startet med `docker exec` kørte som root. Det dokumenterer endnu ikke, hvilken bruger selve Java-processen kører som, fordi et opstartsscript kan have skiftet bruger. [Docker beskriver, at exec starter en ny kommando i containeren](https://docs.docker.com/reference/cli/docker/container/exec/).

#### Min refleksion

Det vigtigste, jeg tog med fra undersøgelsen, var, at arbejdet med en konkret sårbarhed fik mig til at opdage et andet forbedringspunkt i min opsætning. Root som standardbruger er ikke i sig selv et påvist hul, men hvis applikationen også kører som root, kan en fejl få større konsekvenser inde i containeren.

Det gjorde princippet om mindst mulige rettigheder, least privilege, konkret for mig. Applikationen bør kun have de rettigheder, den behøver. En almindelig bruger kan begrænse skaden ved en sikkerhedsbrist, men løser ikke selve en path traversal-fejl. Root i containeren betyder heller ikke automatisk root-adgang til værten.

#### Mulig ændring – endnu ikke afprøvet

[OWASP anbefaler at vælge en bruger til containeren](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html#rule-2-set-a-user). I Docker Compose kan jeg eksempelvis angive følgende under den eksisterende service:

```yaml
services:
  fog:
    user: "10001:10001"
```

Tallene angiver UID og GID. Det er et forslag til opsætning, som skal tilpasses applikationens filrettigheder og eventuelle behov for at skrive til mapper.

- [ ] Kontrollere Java-processens bruger med `docker top fog`.
- [ ] Kontrollere containerens konfigurerede bruger og privileged-indstilling med `docker inspect fog --format 'User={{.Config.User}} Privileged={{.HostConfig.Privileged}}'`.
- [ ] Afprøve en bruger uden root-rettigheder i et lokalt miljø og kontrollere, at applikationen fungerer med de nødvendige filrettigheder.
- [ ] Gemme resultater før og efter ændringen. Bruge en ufarlig testfil med begrænsede rettigheder, hvis jeg vil demonstrere forskellen i læseadgang.

## Hvordan får jeg rettelsen i drift?

Beskriv vejen fra opdatering til build, deployment og kontrol af den kørende version. Notér også, hvad hostingudbyder eller serveradministrator skal håndtere.

## Det jeg stadig er i tvivl om

Spørgsmål fra læsning og afprøvning.
