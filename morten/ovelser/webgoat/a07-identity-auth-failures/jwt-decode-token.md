# JWT – decode token og find brugeren

**Kategori:** Identity & Auth Failure – A07 (JWT)  
**Dato:** 2026-12-02  
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), WebWolf (`http://127.0.0.1:9090/WebWolf/jwt`)  
**Status:** Løst

## Mål

Afkode et givet JWT og finde brugernavnet i det.

## Baggrund

Et JWT består af tre dele adskilt af punktummer: `header.payload.signature`. Header og payload er bare Base64URL-kodet JSON, ikke krypteret. Alle, der har tokenet, kan læse indholdet.

## Fremgangsmåde

1. Jeg kopierede tokenet ind i JWT-værktøjet i WebWolf (`/WebWolf/jwt`).
2. Værktøjet delte tokenet op og afkodede header og payload fra Base64URL.
3. Jeg læste feltet `user_name` i payloaden.

## Request

Tokenet fra opgaven:

```
eyJhbGciOiJIUzI1NiJ9.ew0KICAiYXV0aG9yaXRpZXMiIDogWyAiUk9MRV9BRE1JTiIsICJST0xFX1VTRVIiIF0sDQogICJjbGllbnRfaWQiIDogIm15LWNsaWVudC13aXRoLXNlY3JldCIsDQogICJleHAiIDogMTYwNzA5OTYwOCwNCiAgImp0aSIgOiAiOWJjOTJhNDQtMGIxYS00YzVlLWJlNzAtZGE1MjA3NWI5YTg0IiwNCiAgInNjb3BlIiA6IFsgInJlYWQiLCAid3JpdGUiIF0sDQogICJ1c2VyX25hbWUiIDogInVzZXIiDQp9.9lYaULTuoIDJ86-zKDSntJQyHPpJ2mZAbnWRfel99iI
```

Afkodet payload:

```json
{
  "authorities" : [ "ROLE_ADMIN", "ROLE_USER" ],
  "client_id" : "my-client-with-secret",
  "exp" : 1607099608,
  "jti" : "9bc92a44-0b1a-4c5e-be70-da52075b9a84",
  "scope" : [ "read", "write" ],
  "user_name" : "user"
}
```

## Resultat og bevis

Brugeren i tokenet er `user`. Jeg skrev det ind, og opgaven blev markeret som løst.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS' JWT indeholder `sub` (e-mailen), `userId`, `email`, `role`, `iss`, `exp` og `iat` (`SecurityService`). Tokenet er signeret med HS256, ikke krypteret, så alle med tokenet kan læse brugerens e-mail og rolle.
- Der ligger ingen adgangskoder eller hemmeligheder i payloaden.
- Tokenet ligger i `localStorage`, så alt JavaScript på siden kan læse det.

Testen står i [testlisten](../../../emner/miseos-testliste.md#tokenets-indhold).

## Det jeg lærte

Payloaden i et JWT er ikke hemmelig, fordi Base64URL kun er kodning. Signaturen beskytter mod ændringer, ikke mod aflæsning, så følsomme oplysninger hører ikke hjemme i et JWT.
