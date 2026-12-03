# JWT – refresh token (løst med alg:none)

**Kategori:** Identity & Auth Failure – A07 (JWT)  
**Dato:** 2026-12-02  
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), Burp Suite med Repeater  
**Status:** Løst (via `alg:none`, ikke den tiltænkte refresh-vej)

## Mål

En gammel logfil viser et JWT, Tom brugte til at betale for en ordre. Jeg skal bestille bøgerne, men få Tom til at betale.

## Baggrund

Opgaven peger på en bug bounty-skrivning om refresh tokens: serveren tjekker ikke, om et refresh token hører til det access token, der skal fornys. Et udløbet access token er stadig kryptografisk gyldigt, fordi serverens signatur holder – det er kun `exp`, der gør det ubrugeligt, ikke signaturen.

## Fremgangsmåde

1. Jeg loggede ind som min egen testbruger (Jerry) med Burp som proxy og lagde bøgerne i kurven via `moveToCheckout`.
2. Jeg forsøgte den tiltænkte refresh-vej: mit eget gyldige token i `Authorization` og Toms gamle token som `token`-parameter.
3. Da den vej ikke gik igennem, byggede jeg i stedet et usigneret `alg:none`-token med `user: Tom` i payloaden (samme trick som i [JWT – manipuler token med alg:none](jwt-change-vote.md)) og sendte checkout-requesten med det.

Blindgyder:

- Toms gamle token direkte i `Authorization` blev afvist på `exp` (`JWT expired at 2018-05-13...`). Signaturtjekket blev bestået – det var kun udløbstiden, der stoppede det.
- Mit eget token i `Authorization` + Toms token i body gav `User is not Tom but Jerry`. Serveren tager brugeren fra `Authorization`-headeren, ikke fra `token`-parameteren.
- Kun `token` i body uden `Authorization`-header gav `401`. Uden header kommer requesten slet ikke forbi autentificering.
- Jeg prøvede også at knække nøglen på Toms token med hashcat (`rockyou.txt` og `rockyou-75.txt` + `best64.rule`), som i [JWT – knæk signeringsnøglen](jwt-crack-secret.md). Ingen træffer – lessonen er ikke bygget til offline-knækning.

## Request

```http
POST /WebGoat/JWT/refresh/checkout HTTP/1.1
Host: 127.0.0.1:8081
Authorization: Bearer eyJhbGciOiJub25lIn0.eyJhZG1pbiI6ImZhbHNlIiwidXNlciI6IlRvbSJ9.
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Content-Length: 0
```

## Resultat og bevis

```json
{
  "feedback" : "Nicely found! You solved the assignment with 'alg: none' can you also solve it by using the refresh token?",
  "lessonCompleted" : true
}
```

Opgaven blev løst, men feedbacken gør det klart, at `alg:none` er en sidedør, og at den egentlige sårbarhed er refresh token uden binding til den rigtige bruger. Den rigtige vej har jeg ikke fundet endnu – mine forsøg viser, at serveren ikke lader sig narre så let som i skrivningen. Det står åbent.

## Manglende kontrol

Serveren tager `alg` fra headeren i det token, jeg sender, i stedet for selv at bestemme algoritmen. Ved `alg:none` springes signaturtjekket helt over, og så er `user`-feltet ren tillid – jeg kan skrive hvad som helst.

## Konsekvens

Fordi `Authorization`-headeren direkte bestemmer, hvem checkout'en tilskrives, kan jeg få en vilkårlig bruger til at betale for en ordre uden at kende nogen hemmelighed – jeg skal bare undgå signaturtjekket.

## Rettelse

- Lås den forventede algoritme fast på serveren (fx kun `HS512`), og afvis alt andet, inkl. `none` i alle skrivemåder.
- Brug en whitelist af algoritmer defineret i koden, aldrig den, der står i tokenets egen header.
- En rigtig refresh-funktion skal binde det nye token til samme bruger som det token, der fornys – ikke til hvem der er logget ind lige nu.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS bruger `MACVerifier` fra Nimbus, som kun kan HMAC og ikke læser `alg` fra tokenets header. Et `alg:none`-token afvises, fordi `SignedJWT.parse()` kræver en rigtig signatur-del.
- miseOS har ingen refresh-token-funktion – kun login, der udsteder et nyt JWT hver gang. Hele refresh↔access-mismatch-klassen af fejl er derfor ikke relevant, før jeg eventuelt bygger refresh ind.

Testen står i [testlisten](../../../emner/miseos-testliste.md#tokenvalidering-m074). Se også [JWT-noterne](../../../emner/jwt.md#miseos--min-egen-analyse-af-jwt-koden) og afsnittet om [access- og refresh-tokens](../../../emner/jwt.md#access-tokens-og-refresh-tokens).

## Det jeg lærte

En signatur beskytter kun, hvis serveren selv kræver en bestemt algoritme og ikke lader mig vælge. Jeg fandt én vej ind (`alg:none`), men opgavens feedback viser, at der lå en anden, mere specifik fejl (refresh token uden binding), som jeg endnu ikke har knækket – to huller i samme kode behøver ikke være det samme problem.
