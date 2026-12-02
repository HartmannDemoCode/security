# CSRF (⭐⭐⭐)

**Kategori:** Broken Access Control (A01) – Cross-Site Request Forgery  
**Dato:** 2026-11-29 (første forsøg 2026-11-21)  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community, en lokal webserver som "anden origin"  
**Status:** Løst  
**Hjælp brugt:** Hint i companion guide om at bruge en ekstern HTML-side (htmledit.squarefree.com)

## Mål

Ændre en logget ind brugers navn med en request, der kommer fra en anden origin end Juice Shop, altså uden Juice Shops egen "Edit Profile"-formular.

## Forventet adgangsregel

Kun brugeren selv må ændre sit profilnavn, og kun ved en handling, brugeren selv har udført i Juice Shop. En anden hjemmeside må ikke kunne få min browser til at ændre noget på mine vegne.

## Sådan er opgaven bygget

`POST /profile` genkender brugeren ud fra `token`-cookien. Browseren sender cookies automatisk med, uanset hvilken side formularen kommer fra. Formularen har intet CSRF-token, og serveren tjekker ikke, om requesten kom fra Juice Shop selv.

## Fremgangsmåde

1. Jeg loggede ind i Juice Shop i min almindelige browser.
2. Jeg lavede en HTML-side med en skjult formular til `http://localhost:3000/profile`, som sender sig selv med JavaScript.
3. Jeg åbnede siden fra en anden origin, mens jeg stadig var logget ind. Det virkede ikke (se blindgyderne).
4. I stedet fangede jeg min egen `POST /profile` i Burp og sendte den til Repeater.
5. Jeg satte `Origin: http://htmledit.squarefree.com`, så requesten så ud til at komme fra en anden side.
6. Jeg ændrede `username` til en ny værdi og beholdt min rigtige `token`-cookie.
7. Jeg sendte requesten. Navnet blev ændret, og Score Board viste opgaven som løst.

Blindgyder:
- Live preview på htmledit.squarefree.com gav `500` med `Blocked illegal activity`. Siden kører i en sandboxed iframe, så min cookie blev ikke sendt med.
- En lokal webserver (`python -m http.server`) på en anden port gav samme fejl.
- Undervejs fik jeg også `ERR_CONNECTION_REFUSED` og `404`. Det var mine egne fejl (serveren var ikke startet, og filnavnet var stavet forkert).
- En lokal HTML-fil åbnet som `file://` ændrede faktisk navnet, men Score Board markerede ikke opgaven som løst.

Hvorfor browseren ikke ville: Juice Shop sætter `token`-cookien uden et `SameSite`-flag. Moderne Chrome behandler den så som `SameSite=Lax`, og `Lax` sender ikke cookien med på et cross-site POST. Jeg kendte mønsteret fra en PortSwigger-lab. Først troede jeg, at det handlede om Chromes "Lax+POST"-vindue på to minutter, men forklaringen er bare den almindelige `Lax`-regel.

## Request

HTML-siden, jeg prøvede fra browseren:

```html
<html>
  <body>
    <form action="http://localhost:3000/profile" method="POST">
      <input type="hidden" name="username" value="CSRF account take over" />
    </form>
    <script>
      document.forms[0].submit();
    </script>
  </body>
</html>
```

Requesten, der virkede (sendt fra Burp Repeater):

```http
POST /profile HTTP/1.1
Host: localhost:3000
Content-Type: application/x-www-form-urlencoded
Origin: http://htmledit.squarefree.com
Referer: http://localhost:3000/profile
Cookie: token=<min login-cookie>

username=test
```

Svar:

```http
HTTP/1.1 302 Found
Set-Cookie: token=<nyt token med "username":"test">
Location: /profile
```

## Resultat og bevis

- `302 Found` med en ny `token`-cookie, hvor `username` i payloaden nu er `test`.
- Score Board viste "CSRF" som løst.

## Manglende kontrol

Serveren har intet CSRF-token og afviser ikke en fremmed `Origin`. En gyldig cookie er nok til at ændre profilen, uanset hvilken side der sendte requesten. At Chrome ikke sender cookien med, er browserens standard, ikke noget Juice Shop har bygget ind.

## Konsekvens

En angriber kan lokke en logget ind bruger ind på en side, der ændrer brugerens profil i baggrunden. I en rigtig applikation kan samme mønster ramme skift af e-mail eller adgangskode. At jeg måtte bruge Burp, betyder kun, at en almindelig browser i dag beskytter mod netop denne demo. En ældre browser eller en anden klient er ikke beskyttet.

## Rettelse

- Et CSRF-token i formularen, som serveren validerer ved hver ændring.
- Serveren sætter selv `SameSite=Strict` eller `Lax` på session-cookien i stedet for at stole på browserens standard.
- Serveren afviser følsomme requests, hvor `Origin` ikke er dens egen.

## Overførsel til miseOS

Den tilsvarende funktion i miseOS er profilændring, `PUT /users/{id}` (M076 og MISE-22 i testmatrixen).

Det ved jeg fra koden:
- miseOS bruger ikke cookies til login. Frontenden gemmer JWT'en i `localStorage` og sender den i `Authorization`-headeren. Browseren sætter ikke den header automatisk fra en fremmed side, så klassisk CSRF virker ikke mod API'et.
- Prisen er, at et XSS-hul kan læse tokenet fra `localStorage`. Det er en afvejning, jeg har beskrevet i [JWT-noterne](../../../emner/jwt.md#mine-valg-og-deres-konsekvenser).
- CORS i `ServerConfig` tillader kun to navngivne origins, men `allowCredentials = true` er slået til, selvom API'et ikke bruger cookies. Det gør ingen skade i dag, men bliver relevant, hvis jeg skifter til en `HttpOnly`-cookie.

Hvis jeg en dag flytter tokenet til en cookie, skal jeg tilføje `SameSite` og et CSRF-token samtidig.

Testene står i [testlisten](../../../emner/miseos-testliste.md#profilændring-fra-en-fremmed-side-m076).

## Det jeg lærte

En cookie uden `SameSite` bliver i Chrome behandlet som `Lax` og bliver ikke sendt med på et cross-site POST. Det er browserens beskyttelse, ikke applikationens. Juice Shop har stadig ingen CSRF-beskyttelse selv.
