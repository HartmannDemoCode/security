# Login Bender (⭐⭐⭐)

**Kategori:** Injection – A05  
**Dato:** 2026-11-26  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 2 min

## Mål

Logge ind som Bender uden at kende hans adgangskode.

## Forventet adgangsregel

Samme som i [Login Jim](login-jim.md): Input i loginfelterne må aldrig ændre selve SQL-sætningen.

## Fremgangsmåde

Samme løsning som i [Login Jim](login-jim.md):

1. Jeg fandt Benders e-mail, `bender@juice-sh.op`, i en anmeldelse på forsiden.
2. I login skrev jeg e-mailen efterfulgt af `'--`, så tjekket af adgangskoden blev kommenteret ud.
3. Adgangskoden kunne være hvad som helst.

## Request

```text
Email: bender@juice-sh.op'--
Password: hvadsomhelst
```

## Resultat og bevis

Jeg blev logget ind som Bender, og Score Board viste opgaven som løst.

## Manglende kontrol

Samme fejl som i Login Jim: Serveren sætter input direkte ind i SQL-sætningen.

## Konsekvens

Når angrebet virker på én konto, virker det på alle konti, hvor jeg kender e-mailen.

## Rettelse

Parametriserede queries.

## Overførsel til miseOS

Ikke relevant, af samme grund som i [Login Jim](login-jim.md#overførsel-til-miseos). miseOS bruger Hibernate med parametre.

## Det jeg lærte

Når et angreb virker på én konto, virker det på dem alle, så snart jeg kender e-mailen. Anmeldelser på forsiden gav mig e-mails til begge.
