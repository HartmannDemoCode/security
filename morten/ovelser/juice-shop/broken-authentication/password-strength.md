# Password Strength (⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Chrome DevTools, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 20 min

## Mål

Logge ind med administratorens oprindelige loginoplysninger uden at ændre adgangskoden eller bruge SQL injection.

## Forventet adgangsregel

Administratorens konto skal være beskyttet af en stærk adgangskode, som ikke kan gættes ved almindelige brute force-forsøg.

## Fremgangsmåde

1. Jeg åbnede Chrome DevTools med `F12` og undersøgte JavaScript-koden.
2. Jeg fandt en funktion med administratorens e-mailadresse: `admin@juice-sh.op`.
3. Jeg åbnede Burp Suite og gik til Proxy → HTTP history.
4. Jeg fandt login-requesten og sendte den til Intruder.
5. Jeg satte Intruder op til at afprøve forskellige adgangskoder.
6. Jeg gennemgik resultaterne og fandt adgangskoden `admin123`.
7. Jeg loggede ind som administrator.

Blindgyder: Jeg skulle først finde administratorens e-mailadresse, før jeg kunne teste adgangskoder. Derfor undersøgte jeg frontendens JavaScript-kode.

## Request

JavaScript-koden, jeg fandt:

```javascript
text: `Enter the admin's email address into the **email field**.`,
fixture: `#email`,
resolved: u(`#email`, `admin@juice-sh.op`, {
  replacement: [`juice-sh.op`, `application.domain`]
})
```

Jeg sendte login-requesten til Intruder med administratorens e-mail og testede adgangskoder mod login-endpointet.

Fundne loginoplysninger:

```text
Email: admin@juice-sh.op
Password: admin123
```

## Resultat og bevis

Jeg fandt administratorens adgangskode med Burp Intruder og kunne logge ind med de oprindelige loginoplysninger.

## Manglende kontrol

Administratorens adgangskode var for svag og kunne findes ved brute force. Applikationen har ingen beskyttelse mod gentagne loginforsøg.

## Konsekvens

En angriber kan gætte en svag adgangskode og få adgang til en konto med høje rettigheder. For en administrator kan det give adgang til følsomme oplysninger og administrative funktioner.

## Rettelse

- Kræv stærkere adgangskoder.
- Begræns antallet af loginforsøg.
- Indfør forsinkelse efter gentagne fejlede loginforsøg.
- Overvåg mistænkelige loginforsøg.
- Overvej multifaktorautentifikation (MFA).

## Overførsel til miseOS

Det ved jeg fra koden:
- Der er ingen rate limiting på login, så en ordliste kan køres frit.
- Reglen for adgangskoder er 8 tegn, et stort bogstav og et tal. Der er intet tjek mod lækkede adgangskoder, så fx `Password1` bliver sandsynligvis godtaget.

Testene står i [idélisten](../../../emner/miseos-testliste.md#login-og-registrering-m002-m003).

## Det jeg lærte

Jeg lærte at finde oplysninger i JavaScript-kode med Chrome DevTools og at bruge Burp Intruder til at teste adgangskoder. En svag adgangskode er kun et problem, fordi intet stopper gætterierne.
