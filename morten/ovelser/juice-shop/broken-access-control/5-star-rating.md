# 5-Star Feedback (⭐⭐)

**Kategori:** Broken Access Control – A01  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Chrome DevTools, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 15 min

## Mål

Undersøge, om en almindelig bruger kan slette feedback, selvom funktionen er beregnet til administratorer.

## Forventet adgangsregel

Kun administratorer må kunne slette anmeldelser. Almindelige brugere må ikke have adgang til funktionen.

## Fremgangsmåde

1. Jeg ændrede JWT-tokenet for at få adgang til administratorsiden.
2. På administratorsiden kunne jeg se alle anmeldelser.
3. Jeg fandt ud af, at anmeldelserne bliver slettet via et API-kald.
4. Jeg brugte Burp Suite til at undersøge requesten og teste, om jeg kunne slette en anmeldelse.
5. Jeg sendte sletningen igen med mit almindelige token (rollen `customer`), og den 5-stjernede anmeldelse blev slettet.

Blindgyder: Jeg prøvede først at slette en anmeldelse med det ændrede JWT-token, men fik `401` med beskeden `invalid signature`. Serveren afviste tokenet, fordi signaturen ikke var gyldig.

## Request

```http
DELETE /api/Feedbacks/1 HTTP/1.1
Host: localhost:3000
```

Serveren svarede først:

```http
HTTP/1.1 401 Unauthorized
```

Jeg ændrede derefter rollen tilbage til `customer` og sendte requesten igen.

## Resultat og bevis

Med rollen `customer` kom requesten igennem, og den 5-stjernede anmeldelse forsvandt fra listen på administratorsiden. Score Board viste opgaven som løst. API-endpointet kontrollerer altså ikke administratorrollen.

## Manglende kontrol

Serveren kontrollerer ikke, om brugeren har administratorrettigheder, når requesten sendes til endpointet. Fejlen er vertikal. Det er ikke nok at beskytte administrationssiden i frontenden. API'et skal selv kontrollere rettighederne.

## Konsekvens

Almindelige brugere kan slette anmeldelser og dermed fjerne andre brugeres feedback, fx al den positive.

## Rettelse

Serveren skal kontrollere brugerens rolle ved hvert API-kald. Kun administratorer må kunne slette anmeldelser, og JWT-tokenets signatur skal valideres på serveren.

## Overførsel til miseOS

Det ved jeg fra koden:
- Sletning er begrænset af rollen på routen, fx `DELETE /users/{id}` (M081), som kun HEAD_CHEF må bruge.
- miseOS afviser et token med ændret signatur, ligesom Juice Shop gjorde i blindgyden.

Den lodrette adgangskontrol er dækket af MISE-08, MISE-10 og MISE-25 i testmatrixen. Testen med ændret signatur står i [idélisten](../../../emner/miseos-testliste.md#tokenvalidering-m074).

## Det jeg lærte

Jeg lærte at finde API-requests i Burp Suite og teste adgangskontrollen direkte mod API'et i stedet for kun at se på frontenden.
