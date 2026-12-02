# JWT – manipuler token med alg:none

**Kategori:** Identity & Auth Failure – A07 (JWT)  
**Dato:** 2026-12-02  
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), Burp Suite med intercept  
**Status:** Løst

## Mål

Få adgang til `JWTVotesEndpoint` (`POST /WebGoat/JWT/votings`) som admin ved at ændre `access_token`-cookien, selvom jeg ikke kender serverens hemmelighed.

## Forventet adgangsregel

Kun et token, der er signeret af serveren, må accepteres. Serveren skal selv kontrollere signaturen og afvise alt, der er ændret eller usigneret.

## Fremgangsmåde

1. Jeg afkodede `access_token`-cookien og så, at tokenet brugte `HS512` og indeholdt `admin` og `user`.
2. Jeg ændrede payloaden til `admin:"true"` og satte brugeren.
3. Jeg kunne ikke lave en gyldig `HS512`-signatur uden hemmeligheden, så jeg brugte alg:none-angrebet: Jeg fortæller serveren, at tokenet ikke er signeret.
4. Jeg satte headeren til `{"alg":"none"}` og fjernede signaturen helt, men beholdt det sidste punktum.
5. Jeg lagde det nye token ind som `access_token`-cookie i Burp og sendte requesten igen.

Blindgyder:

Forsøg 1: Jeg ændrede payloaden, men beholdt `HS512` og den gamle signatur.

```
io.jsonwebtoken.SignatureException: JWT signature does not match locally computed signature.
```

Signaturen passede ikke længere til payloaden, og uden hemmeligheden kan den ikke regnes ud igen.

Forsøg 2: Jeg satte `alg` til `none`, men lod den gamle signatur stå.

```
io.jsonwebtoken.MalformedJwtException: JWT string has a digest/signature,
but the header does not reference a valid signature algorithm.
```

Headeren sagde "ikke signeret", men der lå stadig en signatur. Alt efter det sidste punktum skulle slettes.

## Request

Header `{"alg":"none"}`, payload med `admin:"true"` og tom signatur:

```
eyJhbGciOiJub25lIn0.eyJpYXQiOjE3OTcwNzc2ODYsImFkbWluIjoidHJ1ZSIsInVzZXIiOiJKZXJyeSJ9.
```

Formen er `header.payload.` med to punktummer og intet efter det sidste.

Hvis serveren afviser `none` direkte, kan en blacklist, der skelner mellem store og små bogstaver, nogle gange snydes med `{"alg":"None"}` eller `{"alg":"nOnE"}`.

## Resultat og bevis

Serveren accepterede det usignerede token, og `JWTVotesEndpoint` blev markeret som løst.

## Manglende kontrol

Serveren læser `alg` fra det token, angriberen sender, og stoler på det. Ved `none` springer den signaturtjekket over. Angriberen bestemmer altså selv, hvordan tokenet skal verificeres.

## Konsekvens

Alle kan lave et token med de rettigheder, de vil have, fx admin, uden at kende nøglen.

## Rettelse

- Lås den forventede algoritme på serveren (fx kun `HS512`), og afvis alt andet.
- Afvis `none` eksplicit.
- Brug en opsætning, hvor de tilladte algoritmer er en whitelist, og ikke noget der læses fra tokenets egen header.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS udsteder JWT'en ved login og verificerer den ved hver request i `SecurityService.verifyAndExtract`.
- `SignedJWT.parse()` afviser et token med `alg: none`, så jeg får aldrig et usigneret token at arbejde med.
- Signaturen tjekkes med `MACVerifier` og min egen nøgle, før claims bliver læst.
- Algoritmen er ikke låst til HS256 i koden. Det er ikke et hul, fordi `MACVerifier` kun kan HMAC, og en angriber stadig skal kende nøglen, men det ville gøre hensigten tydelig.

Testene står i [testlisten](../../../emner/miseos-testliste.md#tokenvalidering-m074). Se også [JWT-noterne](../../../emner/jwt.md#miseos--min-egen-analyse-af-jwt-koden).

## Det jeg lærte

Et JWT beskytter kun mod ændringer, hvis signaturen faktisk bliver verificeret. Fejlbeskederne fortalte præcis, hvad der manglede: først passede signaturen ikke, og derefter var der en signatur, men ingen algoritme.
