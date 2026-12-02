# Admin Section (⭐⭐)

**Kategori:** Broken Access Control – A01  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Chrome DevTools, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 15 min

## Mål

Få adgang til butikkens administrationsside.

## Forventet adgangsregel

Kun administratorer må kunne tilgå admin-sektionen. Almindelige brugere må ikke have adgang.

## Fremgangsmåde

1. Jeg gik direkte til `/administration` i browseren, men fik en 403-fejl: "You are not allowed to access this page!"
2. Jeg åbnede DevTools med `F12` og gik ind under Sources.
3. Jeg brugte `Ctrl + Shift + F` og søgte efter `admin`.
4. Jeg fandt en JavaScript-funktion (`canActivate()`), som kontrollerer, om brugerens rolle er `admin`.
5. Jeg undersøgte tokenet under Application → Local Storage → token.
6. Jeg brugte Burp Suite til at undersøge requests og responses.

Blindgyder: Jeg prøvede først at åbne `/administration` direkte, men fik en 403-fejl. Jeg havde glemt at undersøge tokenet, som frontenden bruger til at kontrollere brugerens rolle.

## Request

JavaScript-koden, jeg fandt:

```javascript
canActivate() {
    let t = this.loginGuard.tokenDecode();
    return t?.data && t.data.role === $n.admin
        ? !0
        : (this.loginGuard.forbidRoute(), !1);
}
```

Funktionen kontrollerer, om brugeren har rollen `admin`, før administrationssiden åbnes.

Rollen i JWT-tokenets payload:

```json
{
  "data": {
    "id": 26,
    "email": "morten@example.dk",
    "role": "admin"
  }
}
```

## Resultat og bevis

Jeg fandt rollechecket i JavaScript og fik adgang til administrationssektionen. Opgaven blev løst i Juice Shop.

## Manglende kontrol

Applikationen tjekker rollen i frontenden. Serveren skal også selv kontrollere, at brugeren har administratorrettigheder. Fejlen er vertikal: en almindelig bruger får adgang til en højere rolles side.

## Konsekvens

Hvis serveren ikke kontrollerer brugerens rolle, kan almindelige brugere få adgang til administrative funktioner.

## Rettelse

Serveren skal kontrollere brugerens rolle ved hvert admin-kald og validere JWT-tokenets signatur. Man må ikke stole på oplysninger fra browseren alene.

## Overførsel til miseOS

Det ved jeg fra koden:
- Rollerne tjekkes på serveren for hver route, fx `Role.HEAD_CHEF, Role.SOUS_CHEF` på indkøbslisterne. Et rollecheck i frontenden bestemmer ikke noget.
- Rollen kommer fra tokenet og ikke fra databasen. En degraderet head chef kan derfor stadig bruge sit gamle token i op til 30 minutter.

Den lodrette adgangskontrol er dækket af MISE-08, MISE-10, MISE-25 og MISE-26 i testmatrixen. Testen med gamle tokens står i [idélisten](../../../emner/miseos-testliste.md#gamle-tokens-efter-ændringer-på-kontoen).

## Det jeg lærte

Jeg lærte at finde rollechecks i JavaScript med `Ctrl + Shift + F`. Frontendens adgangskontrol er ikke nok. Serveren skal selv kontrollere brugerens rettigheder.
