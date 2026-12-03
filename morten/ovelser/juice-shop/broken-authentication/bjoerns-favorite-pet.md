# Bjoern's Favorite Pet (⭐⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst

## Mål

Nulstille adgangskoden til Bjoerns OWASP-konto via "Forgot Password" med det rigtige svar på hans sikkerhedsspørgsmål.

## Forventet adgangsregel

Kun ejeren af kontoen må kunne nulstille adgangskoden. Det kræver noget, kun ejeren har, fx adgang til sin e-mail, og ikke noget, andre kan finde på nettet.

## Fremgangsmåde

1. Bjoern er manden bag Juice Shop, Bjoern Kimminich. Kontoen er `bjoern@owasp.org`.
2. Da jeg skrev e-mailen under "Forgot Password", viste Juice Shop sikkerhedsspørgsmålet: *Name of your favorite pet?*
3. Tooltippet i Score Board antyder, at han har nævnt svaret, mens et kamera kørte.
4. Jeg søgte på nettet (OSINT) og fandt en video, hvor Bjoern demonstrerer Juice Shop og selv skriver sit kæledyrs navn som svar på sikkerhedsspørgsmålet.
5. Jeg skrev svaret og en ny adgangskode, og opgaven blev løst.

Blindgyder: Brute force af svaret er ikke realistisk, fordi et navn kan være hvad som helst. Svaret skulle findes, ikke gættes.

## Request

Spørgsmålet hentes ud fra e-mailen:

```http
GET /rest/user/security-question?email=bjoern@owasp.org HTTP/1.1
Host: localhost:3000
```

Nulstilling:

```http
POST /rest/user/reset-password HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"email":"bjoern@owasp.org","answer":"Zaya","new":"<ny adgangskode>","repeat":"<ny adgangskode>"}
```

Det første endpoint afslører også, om en e-mail findes. En ukendt e-mail giver intet spørgsmål.

## Resultat og bevis

Adgangskoden blev nulstillet, og Score Board viste opgaven som løst.

## Manglende kontrol

Nulstillingen stoler på et sikkerhedsspørgsmål, hvis svar er offentligt tilgængeligt. OWASP A07 nævner sikkerhedsspørgsmål direkte som en svag måde at gendanne en konto på. Der er heller ingen rate limiting på svarene.

## Konsekvens

En angriber kan overtage en konto alene med information fra sociale medier, videoer eller blogs. Kæledyr, fødeby, skole og mors pigenavn er typisk offentlige eller lette at finde.

## Rettelse

- Fjern sikkerhedsspørgsmål. NIST SP 800-63B fraråder dem.
- Nulstil via et tilfældigt engangslink sendt til brugerens e-mail med kort levetid.
- Svar det samme, uanset om e-mailen findes.
- Rate limiting på nulstilling.

## OSINT: pas på med offentlig information

OSINT (Open Source Intelligence) er information, alle kan finde: sociale medier, videoer, foredrag, GitHub, LinkedIn og blogs. Et "hemmeligt" svar er ikke hemmeligt, hvis man selv har delt det. Det tager jeg med:

- Som udvikler: Jeg bygger aldrig login eller gendannelse på oplysninger, der kan stå på nettet.
- Som bruger: Jeg svarer på sikkerhedsspørgsmål med en tilfældig værdi fra password manageren i stedet for det rigtige svar.
- E-mails, navne og testdata i en offentlig git-historik er også OSINT. Det så jeg selv i miseOS.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS har ingen funktion til glemt adgangskode og ingen sikkerhedsspørgsmål. Hvis jeg tilføjer en, skal den bruge et engangslink på e-mail.
- Mine testbrugeres e-mails lå i den offentlige git-historik (`http-client.env.json`).
- Registreringen afslører, om en e-mail findes (`409 Conflict`).

Testen af registreringen står i [idélisten](../../../emner/miseos-testliste.md#login-og-registrering-m002-m003). Se også [A07-noterne](../../../emner/authentication.md#miseos-mod-de-samme-tricks).

## Det jeg lærte

Et sikkerhedsspørgsmål er kun så hemmeligt som det, personen har delt offentligt. Kontoovertagelse kræver ikke altid teknik. Nogle gange er en søgning på nettet nok.
