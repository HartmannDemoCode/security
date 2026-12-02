# Kodeanalyse og trusselsmodel

## Hvordan er systemet bygget op?

MemberSystem består af en frontend, et API og en database. Ved login udsteder backend et JWT, som frontend gemmer i browserens localStorage og sender med de efterfølgende API-kald.

```mermaid
flowchart LR
    A[Browser / React] -->|HTTP og JWT| B[Java / Javalin API]
    B --> C[Hibernate]
    C --> D[(PostgreSQL)]
```

Systemet har tre roller:

- `SYSTEM_ADMIN`: Kan administrere systemets virksomheder og brugere.
- `COMPANY_ADMIN`: Kan administrere brugere inden for egen virksomhed, med visse begrænsninger.
- `MEMBER`: Har primært adgang til sin egen profil og oplysninger om sin virksomhed.

Jeg har med hjælp fra Codex kortlagt 17 endpoints og gennemgået, hvordan kald går fra routes og controllers videre til services og database. De vigtigste adgangskontroller ligger i backendens services. Frontend skjuler også funktioner afhængigt af rollen, men det er ikke nok til at beskytte API'et.

## Trusselsmodel

Det vigtigste at beskytte er medlemsoplysninger, virksomhedernes data, brugerroller og de tokens, der giver adgang til systemet. Uautoriserede ændringer af roller eller medlemsdata er også et problem.

Jeg tager udgangspunkt i, at man ikke kan stole på input fra browseren. En bruger kan selv sende et API-kald uden at bruge de knapper og begrænsninger, der findes i frontend. Backend skal derfor kontrollere brugerens identitet, rettigheder og adgang til den konkrete ressource.

| Hvem? | Hvad kan gå galt? |
| --- | --- |
| Person uden login | Får adgang til beskyttede funktioner eller registrerer sig i en lukket virksomhed. |
| Almindeligt medlem | Får adgang til andre medlemmers oplysninger eller ændrer sin egen rolle. |
| Virksomhedsadministrator | Får adgang til en anden virksomhed eller ændrer roller uden tilladelse. |
| Tidligere administrator | Bruger et gammelt JWT til handlinger, som rollen ikke længere giver adgang til. |
| Systemadministrator | Fejl eller manglende kontrol ved ændring og sletning af administrative konti. |

Et andet vigtigt punkt er, at en JWT-signatur kan være gyldig, selvom brugerens rolle i databasen er blevet ændret efter login.

## Hvad har kodeanalysen vist?

Jeg har gennemgået arkitekturen (fase 1), adgangskontrollen (fase 2A) og login/JWT/logout (fase 2B). Følgende er de vigtigste mulige problemer. Risikoen er foreløbigt vurderet ud fra konsekvens og sandsynlighed, ikke en formel CVSS-score.

| ID | Muligt problem | Risiko |
| --- | --- | --- |
| AC-002 | Et gammelt JWT kan muligvis bevare administratorrettigheder efter en nedgradering. | Høj |
| AC-001 | Offentlig registrering kan muligvis omgå en virksomheds lukkede registrering. | Middel |
| AUTH-001 | Et kopieret JWT kan muligvis stadig bruges efter logout. | Middel |
| AC-004 | En virksomhedsadministrator kan muligvis omgå beskyttelsen mod sletning af andre administratorer. | Lav–middel |
| AC-003 | Forskellige HTTP-svar (403 og 404) kan afsløre, om et ID eksisterer. | Lav |

### AC-002 – Gamle administratorrettigheder

Når en bruger logger ind, gemmes rollen i JWT'et. Kodeanalysen viser, at flere API-kald bruger denne rolle i stedet for at slå brugerens nuværende rolle op i databasen. Det betyder muligvis, at en tidligere administrator stadig kan udføre administrative handlinger og endda genoprette sin tidligere rolle. Jeg har valgt dette som den vigtigste test, fordi konsekvensen kan være alvorlig, hvis det viser sig at virke i praksis.

### AC-001 – Lukket registrering

Virksomheder kan slå offentlig registrering fra. De lukkede virksomheder bliver filtreret fra i listen, men den statiske analyse viser, at selve registreringsfunktionen ikke kontrollerer flaget. Jeg vil derfor undersøge, om backend faktisk afviser offentlig registrering, når virksomheden er lukket.

### Andre observationer

Logout fjerner tokenet fra browseren, men der er ikke fundet en funktion, der tilbagekalder det på serveren. Det skal vurderes i forhold til den valgte sessionsmodel og kravene til logout. Analysen har også fundet uens håndtering af loginfejl i frontend (AUTH-002) og en designrisiko ved at gemme JWT i localStorage (DR-001). Der er ikke fundet en konkret XSS-sårbarhed.

Der er samtidig flere sikkerhedskontroller i systemet, som ser fornuftige ud i koden: passwords hashes med BCrypt, JWT-signatur og issuer kontrolleres, tokens udløber, og services begrænser adgangen ud fra brugerens rolle og virksomhed. Jeg har ikke fundet en direkte vej for et almindeligt medlem til at ændre sin rolle eller læse andre medlemmers profiler i de gennemgåede kodegrene. Disse kontroller skal også testes.

Ingen af de mulige sårbarheder er endnu bekræftet gennem praktiske tests. De fulde kodehenvisninger findes i `01-ARKITEKTUR.md`, `02-ADGANGSKONTROL.md` og `03-AUTENTIFIKATION.md` i mit kodeprojekts `security-review`-mappe.

## Hvad skal systemet kunne beskytte imod?

Som testgrundlag har jeg valgt, at fjernede administratorrettigheder skal ophøre med det samme, og at brugeren ikke må kunne genoprette dem selv. Slettede brugere skal miste adgang. Lukket offentlig registrering skal håndhæves i backend, og medlemmer og virksomhedsadministratorer må ikke kunne overskride deres respektive adgangsgrænser.

Det er stadig ikke afklaret, om administratorer i samme virksomhed må degradere hinanden, om eksistensen af andre ID'er skal skjules, og om logout skal tilbagekalde alle kopier af et token. Jeg vil derfor ikke automatisk kalde disse forhold sårbarheder.

## Feedback

Jeg vil gerne have feedback på trusselsmodellen og på, om de valgte problemer er relevante for projektets omfang. Der er endnu ikke dokumenteret peer feedback. Hvis jeg får feedback, noterer jeg den og eventuelle ændringer i min testplan.
