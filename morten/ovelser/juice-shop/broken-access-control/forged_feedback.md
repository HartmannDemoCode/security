# Forged Feedback (⭐⭐⭐)

**Kategori:** Broken Access Control – A01  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Chrome DevTools  
**Status:** Løst  
**Tidsforbrug:** ca. 15 min

## Mål

Indsende feedback i en anden brugers navn.

## Forventet adgangsregel

Feedback skal knyttes til den bruger, der er logget ind. En almindelig bruger må ikke kunne indsende feedback på vegne af andre.

## Fremgangsmåde

1. Jeg gik ind på Contact Us-siden i Juice Shop.
2. Jeg åbnede Chrome DevTools med `F12` og gik ind under Elements.
3. Jeg undersøgte HTML-koden for feedback-formularen.
4. Jeg fandt et skjult inputfelt med navnet `userId`.
5. Jeg fjernede attributten `hidden`, så feltet blev synligt på siden.
6. Jeg ændrede bruger-ID'et til en anden brugers ID og indsendte feedbacken.

Blindgyder: Jeg havde først ikke lagt mærke til, at formularen havde et skjult felt. Derfor undersøgte jeg HTML-koden for at finde ud af, hvordan formularen bestemte, hvilken bruger feedbacken tilhørte.

## Request

HTML-koden, jeg fandt:

```html
<input hidden id="userId" type="text">
```

Feltet er skjult i formularen, men det indeholder brugerens ID.

## Resultat og bevis

Jeg kunne ændre værdien i `userId` og indsende feedback i en anden brugers navn. Juice Shop registrerede opgaven som løst.

## Manglende kontrol

Applikationen stoler på bruger-ID'et fra formularen i browseren. Serveren kontrollerer ikke, om den indloggede bruger må indsende feedback på vegne af den bruger, ID'et tilhører. Fejlen er horisontal.

## Konsekvens

En bruger kan indsende falsk feedback i en anden brugers navn og skade personens omdømme.

## Rettelse

Serveren skal selv bestemme, hvilken bruger feedbacken tilhører, ud fra den godkendte session eller JWT. Den må ikke stole på et bruger-ID, der kan ændres i browseren.

## Overførsel til miseOS

Det ved jeg fra koden:
- Hvem der opretter noget, kommer fra det verificerede token (`SecurityUtil.getAuthenticatedUser`) og ikke fra bodyen. Ingen af mine create- eller update-DTO'er har et `userId`-felt.
- Men `stationId` bliver taget direkte fra bodyen i `PUT /users/{id}` og `POST /dish-suggestions`. Det er samme mønster: et felt fra klienten, der bestemmer, hvor noget hører til.

Ekstra felter i bodyen er dækket af MISE-19, MISE-24 og MISE-31 i testmatrixen. Stationstestene står i [idélisten](../../../emner/miseos-testliste.md#station-og-andre-ider-i-requesten).

## Det jeg lærte

Skjulte HTML-felter kan ændres i DevTools, så de er ingen sikkerhedsforanstaltning. Serveren skal altid selv kontrollere, om brugeren må udføre handlingen.
