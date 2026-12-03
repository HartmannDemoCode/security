# Change Bender's Password (⭐⭐⭐⭐⭐)

**Kategori:** Broken Authentication – A07  
**Dato:** 2026-11-29  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst

## Mål

Ændre Benders adgangskode til `slurmCl4ssic` uden at kende hans nuværende adgangskode.

## Forventet adgangsregel

Kun den, der kender den nuværende adgangskode, må sætte en ny. Serveren skal selv kontrollere det ved hvert kald, også når klienten slet ikke sender feltet med.

## Fremgangsmåde

1. Jeg var allerede logget ind som Bender via SQL injection fra [Login Bender](../injection/login-bender.md).
2. Jeg prøvede at skifte adgangskoden under "Change Password". Det fejlede, fordi siden kræver den nuværende adgangskode, som jeg ikke kender.
3. Jeg fandt requesten i Burp (Proxy → HTTP history) for at se, hvordan serveren kontrollerer skiftet.
4. Jeg fjernede `current`-parameteren helt i stedet for at give den en forkert værdi. Serveren svarede `200 OK`, og adgangskoden blev skiftet.
5. Jeg sendte requesten igen med `slurmCl4ssic` som ny adgangskode.
6. Jeg loggede ind som Bender med den nye adgangskode, og Score Board viste opgaven som løst.

Blindgyder: Med en forkert værdi i `current` afviste serveren skiftet. Først da parameteren manglede helt, sprang serveren kontrollen over.

## Request

Normal request (afvises, fordi `current` er forkert):

```http
GET /rest/user/change-password?current=test&new=test1&repeat=test1 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <token>
```

Ændret request uden `current`:

```http
GET /rest/user/change-password?&new=test1&repeat=test1 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <token>
```

Svar:

```http
HTTP/1.1 200 OK
```

Til sidst den adgangskode, opgaven beder om:

```http
GET /rest/user/change-password?new=slurmCl4ssic&repeat=slurmCl4ssic HTTP/1.1
Host: localhost:3000
Authorization: Bearer <token>
```

## Resultat og bevis

- `200 OK` på requesten uden `current`.
- Jeg kunne logge ind som `bender@juice-sh.op` med `slurmCl4ssic` bagefter.
- Score Board viste opgaven som løst.

## Manglende kontrol

Serveren sammenligner kun `current` med den gemte adgangskode, hvis parameteren er sendt med. Mangler den, bliver tjekket sprunget over. Reglen findes reelt kun i frontenden, fordi formularen altid sender feltet.

Fejlen ligger tæt på A01: Jeg kan ændre kontoens adgangskode uden at bevise, at jeg ejer den.

## Konsekvens

Med en aktiv session, fx fra SQL injection, XSS eller et stjålet token, kan en angriber overtage kontoen permanent. Ejeren bliver låst ude, og angriberen har stadig adgang, når sessionen er udløbet.

## Rettelse

- Kræv altid `current`, og afvis requesten med `400 Bad Request`, hvis feltet mangler eller er tomt.
- Sammenlign altid med den hashede adgangskode for den bruger, der er logget ind.
- Rate limiting på skift af adgangskode, så `current` ikke kan brute forces.
- Overvej re-autentificering ved følsomme handlinger som skift af adgangskode og e-mail.

Kodeskitse (Javalin, samme mønster som i miseOS):

```java
ChangePasswordDTO dto = ctx.bodyValidator(ChangePasswordDTO.class)
    .check(p -> p.currentPassword() != null && !p.currentPassword().isBlank(), "Current password cannot be empty")
    .get();

if (!user.verifyPassword(dto.currentPassword()))
    throw new ValidationException("Current password is incorrect");
```

## Overførsel til miseOS

miseOS har den samme funktion: `PATCH /users/{id}/password` (M080 i testmatrixen).

Det ved jeg fra koden:
- `UserController.changePassword` afviser requesten, hvis `currentPassword` mangler eller er tom (`Current password cannot be empty`). Bender-fejlen findes altså ikke i miseOS.
- `UserService.changePassword` sammenligner derefter med den gemte hash og svarer `Current password is incorrect` ved en forkert adgangskode. Det gælder også, når en HEAD_CHEF skifter en andens adgangskode.
- Der er ingen rate limiting. Med et stjålet token kan den nuværende adgangskode derfor brute forces via endpointet.
- Et skift af adgangskode gør ikke gamle tokens ugyldige. Et stjålet token virker stadig, til det udløber.
- `PATCH /users/{id}/email` kræver **ikke** den nuværende adgangskode. Med et stjålet token kan en angriber skifte login-e-mailen og låse ejeren ude. Det er den del af miseOS, der ligner Bender-fejlen mest.

Testene står i [testlisten](../../../emner/miseos-testliste.md#skift-af-adgangskode-og-e-mail-m079-m080). Se også [A07-noterne](../../../emner/authentication.md#det-tager-jeg-med-fra-juice-shop-til-miseos).

## Det jeg lærte

Jeg skal ikke kun prøve en forkert værdi, men også fjerne parameteren helt. En regel, der kun findes i frontenden, findes ikke.
