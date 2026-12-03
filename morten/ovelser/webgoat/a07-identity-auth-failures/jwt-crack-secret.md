# JWT – knæk signeringsnøglen med hashcat

**Kategori:** Identity & Auth Failure – A07 (JWT)
**Dato:** 2026-12-02
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), hashcat 8.1.0, rockyou.txt
**Status:** Løst

## Mål

Få et JWT, finde den HMAC-nøgle tokenet er signeret med via offline brute force/dictionary-angreb, og bruge nøglen til at udstede et nyt, selv-signeret token med `username: WebGoat`.

## Baggrund

Et HS256-token er signeret med en delt hemmelighed (HMAC). Hvis man har tokenet, kan man teste hemmeligheder offline mod signaturen uden at røre serveren – serveren opdager ingenting, fordi der ikke sendes nogen requests under selve knækningen. Er hemmeligheden et almindeligt ord eller en kort sætning, er det et spørgsmål om sekunder med en god ordliste.

## Fremgangsmåde

1. Jeg gemte det udstedte token i en fil (`token.txt`), kun selve JWT-strengen, ingen ekstra linjeskift.
2. Jeg hentede `rockyou.txt` og installerede hashcat (8.1.0, portable, ingen rigtig installation nødvendig).
3. Jeg kørte et dictionary-angreb mod tokenet med hashcats JWT-mode:

   ```
   hashcat -m 16500 -a 0 token.txt rockyou.txt
   ```

4. Første forsøg fejlede på min integrerede AMD-grafik (`Not enough allocatable device memory`) – kortet har kun ca. 2,4 GB allokerbar hukommelse, og hashcats normale workload-profil ville allokere mere end det.
5. Jeg satte workload ned til laveste niveau (`-w 1`), hvilket løser hukommelsesproblemet ved at bruge færre parallelle tråde/mindre batch-størrelse:

   ```
   hashcat -m 16500 -a 0 -w 1 token.txt rockyou.txt
   ```

6. Hashcat fandt nøglen på under et sekund: `business`. 14 millioner passwords blev testet ved ~6,8 millioner hashes/sekund, og nøglen stod tidligt i rockyou.txt.
7. Med nøglen i hånden byggede jeg et nyt token med PyJWT, samme payload-struktur som originalen, men `username` ændret til `WebGoat`, signeret med `business`.

Blindgyde:

Mit første forfalskede token brugte samme `exp` som det originale (kun 60 sekunders gyldighed fra udstedelsen). Da jeg submittede det, var vinduet for længst passeret:

```
Not a valid JWT token, please try again
JWT expired at 2026-12-02T16:52:37Z. Current time: 2026-12-02T19:24:41Z, a difference of 9124690 milliseconds. Allowed clock skew: 0 milliseconds.
```

Fordi jeg selv kender nøglen nu, er det ikke et problem jeg skal arbejde omkring – jeg kan bare sætte `exp` til et tidspunkt langt ude i fremtiden og signere det selv, siden jeg ikke længere er afhængig af en server til at udstede tokenet.

## Request

Originalt token (eksempel, ikke det rigtige opgave-token):

```
eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJXZWJHb2F0IFRva2VuIEJ1aWxkZXIiLCJhdWQiOiJ3ZWJnb2F0Lm9yZyIsImlhdCI6MTc5NjIyNjY5NywiZXhwIjoxNzk2MjI2NzU3LCJzdWIiOiJ0b21Ad2ViZ29hdC5vcmciLCJ1c2VybmFtZSI6IlRvbSIsIkVtYWlsIjoidG9tQHdlYmdvYXQub3JnIiwiUm9sZSI6WyJNYW5hZ2VyIiwiUHJvamVjdCBBZG1pbmlzdHJhdG9yIl19.2NV8colEOhrM4mjSFWBx2Zl0Jdkdht5slad1z5U6a48
```

Forfalsket token med ny `exp` og `username: WebGoat`, signeret med den knækkede nøgle `business`:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJXZWJHb2F0IFRva2VuIEJ1aWxkZXIiLCJhdWQiOiJ3ZWJnb2F0Lm9yZyIsImlhdCI6MTc5NjIzNTk0MSwiZXhwIjoxNzk2MjM5NTQxLCJzdWIiOiJ0b21Ad2ViZ29hdC5vcmciLCJ1c2VybmFtZSI6IldlYkdvYXQiLCJFbWFpbCI6InRvbUB3ZWJnb2F0Lm9yZyIsIlJvbGUiOlsiTWFuYWdlciIsIlByb2plY3QgQWRtaW5pc3RyYXRvciJdfQ.s3I6G_hAkC8DVmAy5wz9hi6xtjhdoxROZovlycPG6tE
```

## Resultat og bevis

Secret key blev fundet (`business`), og opgaven blev løst ved at submitte et nyt token med `username: WebGoat`, signeret med den fundne nøgle.

## Manglende kontrol

Serveren bruger en kort, gættelig HMAC-nøgle til at signere tokens. Signaturen beskytter kun mod forfalskning, hvis angriberen ikke kan regne nøglen ud – og det kunne jeg, fordi `business` ligger i en almindelig ordliste.

## Konsekvens

Når man kender nøglen, kan man signere et vilkårligt token: ændre bruger, rolle, udløbstid, alt. Man er ikke engang afhængig af at sende noget til serveren for at udstede det – man bygger det selv, lokalt, og submitter det direkte.

## Rettelse

- Nøglen skal være lang og tilfældig, ikke et ord eller en sætning – mindst 256 bit, fx `openssl rand -base64 32`.
- Korte eller forudsigelige nøgler bør afvises af koden (minimumslængde på nøglen), ikke kun anbefales.

## Overførsel til miseOS

Det ved jeg fra koden:
- miseOS' `SECRET_KEY` er 32 tilfældige tegn fra min password manager, altså langt over det, en ordliste eller brute force med hashcat kan nå. Det har jeg allerede gennemgået i [JWT-noterne](../../../emner/jwt.md#miseos--min-egen-analyse-af-jwt-koden) under "Weak signing key" – labben her bekræfter bare, hvor hurtigt det går, når nøglen *er* svag (under et sekund for `business`).
- Koden nægter også at starte, hvis nøglen er under 32 bytes, så selv et forsøg på at sætte en kort nøgle ville stoppe appen, ikke bare logge en advarsel.
- Jeg har tidligere fundet rigtige testbruger-tokens liggende i git-historikken (`http-client.env.json`, se [authentication-noterne](../../../emner/authentication.md#det-jeg-vil-undersøge-i-miseos)) – det er præcis den situation, denne lab efterligner. Fordi nøglen er tilfældig og de gamle tokens er udløbet for længst, giver det ikke en reel vej til at forfalske nye tokens.

Testen står i [testlisten](../../../emner/miseos-testliste.md#tokenets-indhold).

## Det jeg lærte

En signatur er kun så stærk som nøglen bag den. HS256 i sig selv er ikke svagt, men en kort eller gættelig hemmelighed gør hele beskyttelsen virkningsløs, fordi angrebet sker offline og uden spor på serveren. Og når man har knækket nøglen, er man ikke begrænset af tokenets oprindelige `exp` – man signerer bare sit eget, med den udløbstid man selv vælger.
