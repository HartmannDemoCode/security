# Reset Jim's Password (⭐⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 20 min

## Mål

Nulstille adgangskoden til Jims konto via "Forgot Password" med det oprindelige svar på hans sikkerhedsspørgsmål.

## Forventet adgangsregel

Kun ejeren af kontoen må kunne nulstille adgangskoden. Det kræver noget, kun ejeren kender eller har, og svaret på et sikkerhedsspørgsmål må hverken kunne gættes eller brute forces.

## Fremgangsmåde

1. Jims konto er `jim@juice-sh.op`.
2. Da jeg skrev e-mailen under "Forgot Password", viste Juice Shop sikkerhedsspørgsmålet: *Your eldest siblings middle name?*
3. Jeg tog nulstillings-requesten over i Burp og sendte den manuelt cirka 10 gange med forskellige svar i `answer`. Jeg blev ikke låst ude eller bremset, så der er ingen rate limiting, og brute force er realistisk.
4. Jeg sendte requesten til Intruder, satte payload-markøren på `answer` og kørte Sniper med en ordliste over de 100 mest almindelige amerikanske mandlige mellemnavne.
5. Svaret skiftede fra fejl til succes ved `Samuel`.
6. Jeg skrev `Samuel` som svar sammen med en ny adgangskode, og opgaven blev løst.

## Request

Spørgsmålet hentes ud fra e-mailen:

```http
GET /rest/user/security-question?email=jim@juice-sh.op HTTP/1.1
Host: localhost:3000
```

Nulstilling med payload-markøren på `answer` i Intruder:

```http
POST /rest/user/reset-password HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"email":"jim@juice-sh.op","answer":"§Samuel§","new":"<ny adgangskode>","repeat":"<ny adgangskode>"}
```

Uden rate limiting er `answer` kun beskyttet af, hvor stor ordlisten skal være. Et mellemnavn ligger i et lille og forudsigeligt udvalg, så Sniper er nok.

## Resultat og bevis

Det rigtige svar gav en vellykket nulstilling, og Score Board viste opgaven som løst.

## Manglende kontrol

- Ingen rate limiting eller lockout på `reset-password`. Jeg kunne sende ubegrænset mange svar.
- Svaret på sikkerhedsspørgsmålet ligger i et lille udvalg, der kan gættes (et mellemnavn).
- Endpointet `security-question` afslører også, om en e-mail findes.

## Konsekvens

En angriber kan overtage kontoen helt automatisk med en ordliste. Det kræver ingen OSINT. Jo mindre og mere forudsigeligt svaret er (navn, by, farve), jo hurtigere falder det.

## Rettelse

- Rate limiting og lockout på nulstilling, fx voksende forsinkelse eller CAPTCHA efter få forsøg.
- Fjern sikkerhedsspørgsmål. NIST SP 800-63B fraråder dem.
- Nulstil via et tilfældigt engangslink sendt til brugerens e-mail med kort levetid.
- Svar det samme, uanset om e-mailen findes.

## Forskel fra Bjoern-opgaven

I [Bjoerns opgave](bjoerns-favorite-pet.md) var brute force ikke realistisk. Et kæledyrsnavn kan være hvad som helst, så svaret skulle findes med OSINT. Her var svaret et mellemnavn fra et lille udvalg, og fordi der ikke var rate limiting, kunne det gættes med Intruder. Samme svaghed, men to forskellige angrebsveje afhængigt af svaret og serverens forsvar.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS har ingen gendannelse via sikkerhedsspørgsmål.
- Ingen af de endpoints, der tjekker en hemmelighed (login og skift af adgangskode), har rate limiting.

Testene står i [idélisten](../../../emner/miseos-testliste.md#login-og-registrering-m002-m003). Se også [A07-noterne](../../../emner/authentication.md#miseos-mod-de-samme-tricks).

## Det jeg lærte

Jeg tester først for rate limiting ved at sende requesten manuelt et par gange. Er der ingen, afgør svarets størrelse, om det kan brute forces. Sniper og en målrettet ordliste slår et lille udvalg hurtigt.
