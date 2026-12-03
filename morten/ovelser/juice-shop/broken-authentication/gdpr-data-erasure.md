# GDPR Data Erasure (⭐⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 25 min

## Mål

Logge ind på Chris' konto, selvom den er blevet "slettet".

## Forventet adgangsregel

En slettet konto må ikke kunne bruges til at logge ind. Når en bruger beder om at blive slettet, skal brugerens data være væk eller anonymiseret.

## Fremgangsmåde

1. Chris' konto er `chris.pike@juice-sh.op`.
2. Kontoen er ikke fjernet fra databasen. Den er kun markeret med et `deletedAt`-tidsstempel (soft delete), så rækken ligger der stadig.
3. Login-feltet er sårbart over for SQL injection. Jeg afsluttede e-mail-strengen og kommenterede resten af forespørgslen væk, så både tjekket af adgangskoden og `deletedAt`-filteret forsvandt:

   ```text
   Email: chris.pike@juice-sh.op'--
   Password: test
   ```

4. Jeg blev logget ind som Chris, og opgaven blev løst.

## Request

```http
POST /rest/user/login HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"email":"chris.pike@juice-sh.op'--","password":"x"}
```

Forespørgslen bliver reelt:

```sql
SELECT * FROM Users WHERE email = 'chris.pike@juice-sh.op'-- ' AND password = '...' AND deletedAt IS NULL
```

Alt efter `--` er en kommentar, så kun betingelsen på `email` tæller.

## Resultat og bevis

Jeg blev logget ind på den "slettede" konto, og Score Board viste opgaven som løst.

## Manglende kontrol

- Login bygger SQL ved at sætte tekst sammen i stedet for at bruge parametre. Det giver SQL injection.
- "Sletning" er soft delete. Data findes stadig og kan hentes frem.

## Konsekvens

En bruger, der tror, at kontoen er slettet, kan stadig blive overtaget, og data ligger der stadig. Det er både et loginproblem og et GDPR-problem.

## Rettelse

- Parametriserede forespørgsler (prepared statements).
- Ægte sletning: slet eller anonymisér rækken i stedet for bare at sætte et flag.

## Overførsel til miseOS

Det ved jeg fra koden:
- Alle queries i miseOS bruger navngivne parametre, så login kan ikke omgås med `'--`.
- `UserDAO.delete` sletter brugeren helt med `em.remove`. Det er ikke soft delete. Jeg ved ikke, hvad der sker med brugerens råvareanmodninger og retforslag.
- Serveren slår ikke brugeren op, når et token bliver brugt. En slettet brugers token virker derfor sandsynligvis, til det udløber.

Testene står i [idélisten](../../../emner/miseos-testliste.md#sletning-af-brugere-m081) og under [Gamle tokens](../../../emner/miseos-testliste.md#gamle-tokens-efter-ændringer-på-kontoen).

## Det jeg lærte

"Slettet" i en database betyder ikke altid væk. Soft delete skjuler kun data, og en SQL injection kan hente det frem igen.
