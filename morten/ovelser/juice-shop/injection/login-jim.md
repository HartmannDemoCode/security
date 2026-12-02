# Login Jim (⭐⭐⭐)

**Kategori:** Injection – A05  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 5 min

## Mål

Logge ind som Jim uden at kende hans adgangskode.

## Forventet adgangsregel

Kun den, der kender Jims adgangskode, må kunne logge ind som Jim. Det, brugeren skriver i loginfelterne, må aldrig ændre selve SQL-sætningen.

## Fremgangsmåde

1. Jeg fandt Jims e-mail, `jim@juice-sh.op`, under en anmeldelse af et produkt på forsiden.
2. I login skrev jeg e-mailen efterfulgt af `'--`, så resten af SQL-sætningen, inklusive tjekket af adgangskoden, blev kommenteret ud.
3. Adgangskoden kunne være hvad som helst, og jeg blev logget ind som Jim.

## Request

```text
Email: jim@juice-sh.op'--
Password: hvadsomhelst
```

## Resultat og bevis

Jeg blev logget ind som Jim, og Score Board viste opgaven som løst.

## Manglende kontrol

Serveren bygger SQL-sætningen ved at sætte input direkte ind i teksten, så `'` afslutter strengen og `--` fjerner resten:

```sql
SELECT * FROM Users WHERE email = 'jim@juice-sh.op'--' AND password = '...'
```

## Konsekvens

Alle, der kender en brugers e-mail, kan logge ind som brugeren.

## Rettelse

Parametriserede queries, så input aldrig bliver en del af SQL-koden.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS bruger Hibernate (JPA), og alle queries bruger navngivne parametre med `setParameter`. Der er ingen native SQL.
- Det eneste sted, hvor tekst sættes sammen, er `ORDER BY` i `DishSuggestionDAO`. Her vælges kolonnen fra en fast liste i en `switch` og ikke fra brugerens input.

Inputvalidering er et ekstra lag, men det er parametrene, der beskytter. Kontroltesten af sorteringen står i [idélisten](../../../emner/miseos-testliste.md#injection).

## Det jeg lærte

E-mails, der vises offentligt (her i en anmeldelse), giver angriberen halvdelen af loginoplysningerne. Med SQL injection er den anden halvdel unødvendig.
