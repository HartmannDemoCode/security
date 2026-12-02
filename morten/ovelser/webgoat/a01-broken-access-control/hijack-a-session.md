# Hijack a session

**Kategori:** Broken Access Control – A01  
**Dato:** 2026-12-02  
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`)  
**Status:** Løst

## Mål

Forudsige værdien af `hijack_cookie`, som WebGoat bruger til at skelne mellem loggede ind og anonyme brugere, og få adgang under "Account Access" uden at kende brugernavn og adgangskode.

## Forventet adgangsregel

Kun den bruger, der har logget ind, må have sit session-ID. Et session-ID skal være så tilfældigt, at ingen kan gætte eller regne sig frem til et andet.

## Fremgangsmåde

1. 
2. 
3. 

Blindgyder: 

## Request

```http

```

## Resultat og bevis

## Manglende kontrol

Session-ID'et er forudsigeligt. Når næste værdi kan regnes ud fra de tidligere, beskytter cookien ikke mod, at en anden overtager sessionen.

## Konsekvens

En angriber kan overtage en anden brugers session uden at kende brugernavn eller adgangskode.

## Rettelse

- Session-ID'er skal laves med en kryptografisk sikker tilfældighedsgenerator og have nok entropi (OWASP anbefaler mindst 64 bit).
- Brug frameworkets egen sessionshåndtering i stedet for en hjemmelavet tæller eller et tidsstempel.
- Lav et nyt session-ID ved login.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS har ingen session-ID'er på serveren. Efter login får brugeren en JWT, der er signeret med HS256 og en tilfældig nøgle på 32 tegn (`SECRET_KEY`).
- Indholdet af et token kan godt forudsiges (`userId`, `email`, `role`, `exp`, `iat`), men uden nøglen kan signaturen ikke regnes ud. Derfor kan et token ikke forfalskes ved at gætte.
- Den svage side er i stedet, at et token kan blive stjålet: Det ligger i `localStorage`, og WebSocket-forbindelsen sender det i URL'en, så det kan ende i logfiler.

Testene står i [idélisten](../../../emner/miseos-testliste.md#tokenvalidering-m074).

## Det jeg lærte

