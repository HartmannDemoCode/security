# HTTP Parameter Pollution – overfør penge til attacker

**Kategori:** Identity & Auth Failure – A07 (HTTP Parameter Pollution)  
**Dato:** 2026-12-02  
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), Burp Suite med intercept  
**Status:** Løst

## Mål

I lektionen "HTTP Parameter Pollution" (assignment 2) skal en overførsel på 100 ende hos `attacker` i stedet for den tilsigtede modtager `alice`.

## Forventet adgangsregel

En overførsel skal gå til præcis den modtager, formularen angiver. Serveren skal entydigt kunne afgøre modtageren ud fra requesten.

## Fremgangsmåde

1. Jeg slog intercept til i Burp og fangede POST-requesten til `/WebGoat/HttpParameterPollution/transfer`.
2. Jeg prøvede forskellige HPP-varianter for at ændre modtageren.
3. Jeg sendte `recipient` to gange i samme body: én gang med den tilsigtede modtager og én gang med `attacker`.
4. Serveren brugte den sidste værdi, og pengene landede hos `attacker`.

Blindgyder: I mit første forsøg skrev jeg `recipent` (uden det andet `i`). Serveren ignorerede det ukendte felt, og pengene blev hos `alice`. Pointen i HPP er at sende det **samme** parameternavn flere gange, ikke to forskellige navne.

## Request

Virkede ikke (stavefejl):

```
recipient=alice&recipent=attacker&amount=100
```

Virkede (dubleret parameter):

```http
POST /WebGoat/HttpParameterPollution/transfer HTTP/1.1
Host: 127.0.0.1:8081
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
Cookie: JSESSIONID=<session>

recipient=alice&recipient=attacker&amount=100
```

## Resultat og bevis

Overførslen på 100 gik til `attacker`, og lektionen blev markeret som løst.

## Manglende kontrol

- Serveren håndterer ikke dublerede parametre entydigt. Når `recipient` står to gange, vælger den bare den sidste i stedet for at afvise requesten.
- Modtageren burde være bundet til noget, serveren selv kontrollerer, fx en valgt modtager i sessionen eller et valideret id, og ikke et frit felt i bodyen.

## Konsekvens

En angriber kan dublere parametre og styre, hvilken værdi serveren bruger. Det kan omgå validering i frontenden eller i et mellemliggende lag, fx en WAF, der kun tjekker den første forekomst, mens backenden bruger den sidste.

## Rettelse

- Afvis requests, hvor en forventet parameter står mere end én gang.
- Valider input ét sted, så frontend, WAF og backend er enige om, hvilken værdi der gælder.
- Bind følsomme felter som modtager til noget på serveren i stedet for klientens body.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS læser query-parametre med Javalins `ctx.queryParam()` via `RequestUtil`. Den giver den første værdi, hvis en parameter står flere gange.
- Bodies er JSON og læses med Javalins Jackson. Jeg har ikke slået detektion af dublerede nøgler til, så Jackson tager den sidste værdi uden fejl.
- Ejerskab afgøres ud fra brugeren i det verificerede JWT og id'et i stien (`validateOwnershipOrAdmin`), ikke ud fra et felt i bodyen. Det er den rigtige måde at binde "hvem" til serveren på.

Testene står i [testlisten](../../../emner/miseos-testliste.md#dublerede-parametre).

## Det jeg lærte

HPP udnytter, at forskellige lag kan vælge forskellige forekomster af samme parameter. Når noget "burde virke", tjekker jeg parameternavnet tegn for tegn, fordi en stavefejl ligner en fejlslagen exploit.
