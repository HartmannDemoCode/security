# Security – MemberSystem

Dette er mit projekt i valgfaget Security på datamatikeruddannelsen. Jeg har valgt at arbejde videre med det medlemsadministrationssystem, jeg tidligere har udviklet på 3. semester.

Jeg vil undersøge, hvor godt systemet beskytter brugernes oplysninger, og om man kan omgå de rettigheder, der er sat op i systemet. Mit fokus er især login, JWT og adgangskontrol i backend. Ideen er at finde nogle konkrete problemer, teste dem i praksis og se, hvordan de kan løses.

## Læsevejledning

Jeg har delt mit arbejde op i fire dokumenter, så det er nemmere at følge projektet:

- [01 – Projekt og metode](01-projekt-og-metode.md): Hvad jeg vil undersøge, min problemformulering, læringsmål og hvordan jeg arbejder.
- [02 – Kodeanalyse og trusselsmodel](02-kodeanalyse-og-trusselsmodel.md): Hvordan systemet er bygget op, og hvilke mulige sikkerhedsproblemer jeg har fundet.
- [03 – Testplan og fremdrift](03-testplan-og-fremdrift.md): Hvad jeg har nået, hvad jeg vil teste, og min plan frem mod aflevering.
- [04 – Rapportdisposition](04-rapportdisposition.md): Min foreløbige plan for den endelige rapport.

De mere detaljerede analyser ligger i mappen `security-review` i mit kodeprojekt. De indeholder blandt andet endpointoversigter og henvisninger til de relevante steder i kildekoden. Jeg har brugt Codex som hjælp til at gennemgå koden og strukturere noterne.

## Hvor langt er jeg? (2. december 2026)

Jeg har gennemgået systemets arkitektur, de tre brugerroller og 17 API-endpoints. Derefter har jeg undersøgt, hvordan login og adgangskontrol fungerer i koden.

Der er især to ting, jeg gerne vil undersøge nærmere:

- Om en tidligere administrator kan beholde sine rettigheder ved at bruge et gammelt JWT, selv efter at rollen er blevet fjernet.
- Om man kan registrere sig gennem API'et, selvom en virksomhed har lukket for offentlig registrering.

Den 1. december fik jeg sat en separat kopi af systemet op med en lokal PostgreSQL-database i Docker. Backend og frontend blev startet, og jeg fik installeret Burp Suite og adgang til frontend gennem Burps browser.

Jeg mangler at kontrollere login og API-trafik gennem Burp, oprette de øvrige testbrugere og færdiggøre kontrollen af testmiljøet. Jeg har endnu ikke gennemført selve sikkerhedstestene eller lavet rettelser i koden. De mulige problemer bygger derfor stadig på kodeanalysen.

## Næste skridt

Jeg vil prioritere de to problemer ovenfor og dokumentere, hvad der sker før og efter en eventuel rettelse. Hvis tiden bliver knap, vil jeg hellere gennemføre én god undersøgelse end flere, jeg ikke når at dokumentere ordentligt.

Rapporten skal fylde 8–12 normalsider og afleveres den 9. december 2026 kl. 10.00. Den mundtlige eksamen er den 15. december.
