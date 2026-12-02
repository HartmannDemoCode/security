# Projektbeskrivelse og metode

## Baggrund

Jeg har valgt mit tidligere MemberSystem-projekt, fordi jeg allerede kender systemet og selv har været med til at udvikle det. Det giver mig mulighed for at arbejde med sikkerhed i en rigtig webapplikation frem for kun at læse teori eller lave øvelser i et system, jeg ikke kender.

Systemet bruges til medlemsadministration og består af en React-frontend, et REST API skrevet i Java 17 med Javalin og en PostgreSQL-database med Hibernate. Brugere logger ind med JWT og har forskellige roller, som bestemmer, hvad de må i systemet.

## Problemformulering

Hvordan kan sikkerheden i et eksisterende medlemsadministrationssystem med frontend og REST API undersøges og forbedres med særligt fokus på autentifikation og adgangskontrol, og hvordan kan effekten af de implementerede sikkerhedsforanstaltninger dokumenteres gennem praktiske tests?

Jeg vil især undersøge følgende:

- Hvilke sikkerhedsrisici er der i systemet, og hvor i koden bliver brugernes rettigheder kontrolleret?
- Kan man få adgang til oplysninger eller funktioner, som man ikke burde have adgang til?
- Hvordan kan eventuelle problemer løses, og hvordan kan jeg teste, at løsningen virker uden at ødelægge andre funktioner?

## Hvad vil jeg lære?

Jeg vil gerne blive bedre til at tænke sikkerhed ind i udviklingen af software. Jeg vil især lære forskellen på autentifikation (hvem brugeren er) og autorisation (hvad brugeren må), forstå hvordan JWT fungerer, og hvordan man tester adgangskontrol i et REST API.

Jeg vil også lære at bruge Burp Suite til at undersøge HTTP-requests og responses. Målet er, at jeg selv kan forklare, hvorfor et problem opstår, vurdere hvor alvorligt det er og vise, hvordan en rettelse virker.

## Afgrænsning

Jeg fokuserer på login, JWT, brugerroller og adgang til medlemmer og virksomheder. Jeg vil blandt andet undersøge, om direkte API-kald kan omgå de regler, som systemet skal håndhæve (herunder BOLA/IDOR).

Jeg har valgt ikke at lave en fuld sikkerhedsgennemgang af hele systemet. XSS, SQL injection, netværkssikkerhed, afhængigheder og deployment bliver ikke undersøgt systematisk i dette projekt. Inputvalidering, logout og andre relaterede forhold kan inddrages, hvis tiden tillader det. ZAP og Linux kan bruges som supplement, men er ikke hovedfokus.

Alle praktiske tests skal foregå på min egen lokale kopi med en separat database, nye lokale nøgler og fiktive brugere. Jeg tester ikke produktionssystemet eller andre systemer uden tilladelse. Passwords, tokens og rigtige personoplysninger skal ikke med i rapporten eller i Git.

## Hvordan arbejder jeg?

1. Få overblik over systemet, dets roller og API-endpoints.
2. Gennemgå koden for at finde steder, hvor autentifikation eller adgangskontrol kan være mangelfuld.
3. Opsætte et lokalt testmiljø med testdata.
4. Teste udvalgte problemer med Burp Suite og sammenligne resultatet med den forventede adfærd.
5. Vurdere risikoen og lave relevante ændringer i koden, hvis et problem bliver bekræftet.
6. Gentage testene og kontrollere, at normale brugerfunktioner stadig virker.

Jeg har brugt Codex til at hjælpe med den statiske kodegennemgang. Det betyder, at koden er blevet læst, uden at systemet blev kørt under analysen. De detaljerede notater bruges som udgangspunkt for mine egne praktiske tests. Jeg vil ikke betragte et forslag fra Codex som en bekræftet sårbarhed, før jeg har undersøgt det nærmere.

## Værktøjer og materiale

- Codex – hjælp til kodeanalyse og dokumentation.
- Burp Suite Community Edition – til at se og undersøge HTTP-trafikken. Installeret den 1. december.
- Docker og PostgreSQL – til den separate lokale testdatabase.
- Git – til at holde styr på den oprindelige kode og eventuelle rettelser.
- Browserens udviklerværktøjer og en API-klient, hvis det bliver nødvendigt. Projektets egne tests kan også bruges til at kontrollere rettelser.

Fagligt tager jeg udgangspunkt i følgende materiale:

- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP – Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

Jeg har desuden Packt-kurserne *Hands-On Web App Pentesting*, *Practical Pentesting* og *Security Fundamentals* som mulige ekstra ressourcer. Jeg har ikke dokumenteret gennemførte kursusmoduler endnu.
