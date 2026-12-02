# Reset Bender's Password (⭐⭐⭐⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 15 min

## Mål

Nulstille adgangskoden til Benders konto via "Forgot Password" med det oprindelige svar på hans sikkerhedsspørgsmål.

## Forventet adgangsregel

Kun ejeren af kontoen må kunne nulstille adgangskoden. Svaret på et sikkerhedsspørgsmål må hverken kunne findes på nettet eller gættes.

## Fremgangsmåde

1. Jeg fandt Bender i en produktanmeldelse i shoppen, hvor hans e-mail stod: `bender@juice-sh.op`.
2. Jeg skrev e-mailen under "Forgot Password", og Juice Shop viste sikkerhedsspørgsmålet: *Company you first work for as an adult?*
3. Jeg søgte på karakteren (OSINT) og fandt firmaet, han først arbejdede for: Stop'n'Drop.
4. Ordet var klart, men ikke tegnsætningen (apostroffer, bindestreger, store og små bogstaver). Derfor lavede jeg en kort liste med varianter af samme ord i stedet for tilfældige ord.
5. Jeg kørte listen i Intruder (Sniper) på `answer`-feltet. Der er ingen rate limiting på `reset-password`, så varianterne kunne køres frit.
6. Svaret `Stop'n'Drop` gav succes, og adgangskoden blev nulstillet.

## Request

```http
POST /rest/user/reset-password HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"email":"bender@juice-sh.op","answer":"§Stop'n'Drop§","new":"<ny adgangskode>","repeat":"<ny adgangskode>"}
```

Listen med varianter af samme ord:

```text
Stop'n'Drop
Stop'n Drop
Stop n Drop
Stop-n-Drop
StopnDrop
Stop'N'Drop
```

JSON kræver escaping af `"`, men ikke af `'`, så apostroffer skrives direkte i payloaden.

## Resultat og bevis

Adgangskoden blev nulstillet med svaret `Stop'n'Drop`, og Score Board viste opgaven som løst.

## Manglende kontrol

- Ingen rate limiting eller lockout på `reset-password`.
- Svaret bygger på et sikkerhedsspørgsmål, hvor svaret kan findes via OSINT (firma, by, skole).

## Konsekvens

En angriber kan overtage kontoen med en søgning på nettet og en kort liste med stavevarianter.

## Rettelse

- Rate limiting og lockout på nulstilling.
- Fjern sikkerhedsspørgsmål. NIST SP 800-63B fraråder dem.
- Nulstil via engangslink på e-mail med kort levetid.

## Forskel fra Jim-opgaven

Hos [Jim](reset-jims-password.md) var svaret et ukendt mellemnavn fra en stor ordliste. Her kendte jeg ordet fra OSINT, og det eneste ukendte var tegnsætningen. Derfor var en kort liste med stavevarianter nok. Svagheden er den samme (ingen rate limiting), men listen er mindre og mere målrettet.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS har ingen "glemt adgangskode" og ingen sikkerhedsspørgsmål.
- Pointen om rate limiting gælder stadig: Hverken login eller skift af adgangskode begrænser antallet af forsøg.

Testene står i [idélisten](../../../emner/miseos-testliste.md#login-og-registrering-m002-m003).

## Det jeg lærte

Når OSINT giver mig selve ordet, men ikke den præcise skrivemåde, er en lille liste med varianter nok, så længe serveren ikke begrænser antallet af forsøg.
