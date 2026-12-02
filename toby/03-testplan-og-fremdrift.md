# Testplan, fremdrift og læringslog

Opdateret 2. december 2026.

## Hvad har jeg nået?

| Dato | Arbejde |
| --- | --- |
| 17. november | Afgrænsede projektet og gennemgik arkitektur, adgangskontrol og JWT med hjælp fra Codex (fase 1, 2A og 2B). |
| 26. november | Samlede projektbeskrivelse, trusselsmodel og plan for de praktiske tests. |
| 1. december | Oprettede separat projektkopi og lokal database, byggede backend, installerede frontend-dependencies og Burp Suite. Fik startet begge dele af systemet. |

Jeg er i gang med fase 3A, som er klargøring af testmiljøet. Opsætningsvejledningen er færdig, og miljøet har været startet. Fase 3B (de praktiske sikkerhedstests) er endnu ikke påbegyndt.

## Testmiljø

| Del | Opsætning |
| --- | --- |
| Backend | Java 17.0.18 / Javalin 6.3.0 – `http://localhost:7070` |
| Frontend | React / Vite 8.0.10 – lokal port 5173 |
| Database | PostgreSQL 16 i Docker – `127.0.0.1:55432`, database `member_security_3a` |
| Værktøjer | Maven 3.9.16, Node.js 24.15.0, npm 11.12.1, Docker Desktop 4.59.0 og Burp Suite Community Edition |
| JWT | Separat lokal nøgle og en levetid på én time |

Jeg har valgt en separat database, så jeg ikke ændrer data i det oprindelige system. Backend bruger sin egen databasebruger uden superuserrettigheder. Ved første opstart blev tabellerne og den første administrator oprettet. Frontend svarer med HTTP 200, og adgang gennem Burps browser virkede efter ændring af Vites binding til IPv4 (`127.0.0.1`). Login og CORS gennem Burp mangler stadig at blive kontrolleret.

Ved installation af frontend rapporterede npm 14 mulige sårbarheder i afhængighederne (1 lav, 4 moderate, 8 høje og 1 kritisk). Jeg har ikke undersøgt, om de kan udnyttes i systemet. Jeg har derfor heller ikke opdateret afhængighederne som en del af denne undersøgelse.

Inden jeg tester:

- [ ] Kontrollere netværksisolering, da backend lytter på alle interfaces.
- [ ] Kontrollere login og API-trafik gennem Burp, herunder den korrekte lokale frontend-origin.
- [ ] Oprette de planlagte testkonti og to testvirksomheder.
- [ ] Registrere kodeversion/commit, Burp-version og testbrugernes ID'er.
- [ ] Fastsætte og dokumentere, hvordan data nulstilles mellem tests.

## Testdata

Jeg planlægger to testvirksomheder: A med åben registrering og B med lukket registrering. Der skal være én virksomhedsadministrator i hver, to medlemmer i A og ét medlem i B samt en separat systemadministrator til kontrol. Den eksisterende bootstrap-konto og dens tekniske virksomhed håndteres som beskrevet i opsætningsvejledningen `04-TESTMILJOE.md` i `security-review`.

De planlagte testkonti er endnu ikke oprettet. Jeg bruger udelukkende fiktive data og gemmer ikke passwords eller JWT'er i dokumentationen. Testdatabasen er gemt i et Docker-volume, så den kan bruges igen efter nedlukning.

## Hvad vil jeg teste?

Jeg starter med de to vigtigste fund og bruger derefter tiden på relevante kontroltests. Tabellen viser forventningerne, ikke resultaterne.

| Test | Hvad undersøger jeg? | Forventet sikker adfærd |
| --- | --- | --- |
| T02 / AC-002 | Gammelt JWT efter fjernelse af en administratorrolle. | De tidligere rettigheder ophører straks, og brugeren kan ikke genoprette rollen selv. |
| T03 / AC-001 | Offentlig registrering i en lukket virksomhed. | Backend afviser registrering uden at oprette en bruger; åben registrering virker stadig. |
| T01 | Adgang uden et gyldigt JWT. | Beskyttede data og funktioner afvises. |
| T04 | Adgang til andre medlemmer og virksomheder. | Brugeren får kun adgang inden for sine rettigheder. |
| T05 / AC-004 | Ændring og sletning af andre administratorer. | Kun ændringer, der følger de valgte regler, accepteres. |
| T06 / AC-003 | HTTP 403 og 404 for fremmede og ukendte ID'er. | Ingen utilsigtet afsløring af oplysninger ud over det valgte API-design. |
| T07 / AUTH-001 | Gyldigheden af et token efter logout. | Vurderes i forhold til den valgte logoutpolitik. |
| T08 | Normal funktionalitet efter en rettelse. | Tilladte handlinger virker stadig. |

Alle testene er endnu ikke udført. Test af en slettet brugers adgang kan også indgå som supplement til T02. T05–T07 prioriteres kun, hvis der er tid og de relevante regler er afklaret.

## Hvordan dokumenterer jeg testene?

For hver test vil jeg notere dato, kodeversion, rolle, endpoint, forventet resultat og hvad der faktisk sker. Jeg gemmer relevante screenshots eller redigerede request-/responseuddrag uden tokens og passwords.

Hvis jeg finder et problem, vil jeg beskrive årsagen i koden, risikoen og min rettelse. Derefter gentager jeg testen med samme forudsætninger og kontrollerer også, at almindelig funktionalitet stadig virker. En test, som ikke bekræfter et mistænkt problem, er også et resultat.

Jeg bruger denne korte skabelon, når jeg gennemfører en test:

- Test-ID, dato og kodeversion:
- Testbruger, endpoint og forudsætninger:
- Forventet resultat og fremgangsmåde:
- Faktisk resultat (HTTP-svar og eventuelle dataændringer):
- Evidens og vurdering af risiko:
- Eventuel rettelse (fil/commit):
- Resultat efter rettelse og kontrol af normal funktionalitet:

## Læringslog

**17. november:** Kodegennemgangen gav mig et overblik over, hvor rettighederne bliver kontrolleret. Et vigtigt punkt at undersøge er forskellen på de oplysninger, der står i JWT'et, og brugerens nuværende rolle i databasen.

**26. november:** Jeg samlede mine noter og valgte at fokusere på et mindre antal konkrete problemer frem for en bred sikkerhedsundersøgelse.

**1. december:** Jeg arbejdede med lokal opsætning, Docker, miljøvariabler og Burp Suite. Jeg stødte på et problem med forbindelsen til frontend via localhost, som blev løst ved at binde Vite til IPv4. Opsætningen viste også, hvorfor det er vigtigt at skelne mellem en separat database og et netværksisoleret testmiljø.

Jeg vil tilføje flere noter efter de praktiske tests: hvad jeg prøvede, hvad jeg observerede, og hvad jeg vil ændre eller undersøge bagefter.

## Plan frem mod aflevering

| Dato | Planlagt arbejde |
| --- | --- |
| 3. december | Færdiggøre testmiljø og starte AC-002. |
| 4.–5. december | Praktiske tests, relevante rettelser og gentest. Prioritere AC-001, hvis tiden tillader det. |
| 6.–7. december | Samle resultater og skrive rapporten færdig. Rapportskrivning kan begynde sideløbende med testene. |
| 8. december | Korrektur, kilder, bilag og helst aflevering. |
| 9. december kl. 10.00 | Afleveringsfrist. |
| 10.–14. december | Forberede demonstration og mundtlig eksamen. |
| 15. december | Mundtlig eksamen. |

Min minimumsplan er én veldokumenteret praktisk undersøgelse med en rettelse og gentest, hvis problemet bliver bekræftet. Hvis det ikke bliver bekræftet, dokumenterer jeg resultatet og prioriterer næste relevante test.
