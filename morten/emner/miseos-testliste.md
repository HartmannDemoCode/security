# miseOS: idéliste til tests

Her samler jeg mulige svagheder i miseOS, som jeg har fået øje på gennem øvelserne i Juice Shop og WebGoat og ved at læse min egen kode. Det er observationer, ikke bekræftede fund. Hver idé har en test, der kan vise, om svagheden findes. Viser testen en fejl, flytter jeg den over i [testmatrixen](adgangskontrol/miseos-adgangskontrol.xlsx) som et rigtigt fund.

- Stier er relative til `/api/v1`.
- M- og MISE-numre henviser til testmatrixen. Står der "ny", findes testen ikke i matrixen endnu.
- Kodegrundlag: miseOS commit `8162c94`.
- Øvelsesnoterne forklarer, hvorfor idéen er relevant. Her står kun observation, test og resultat.

Sådan tester jeg:
1. Jeg tester lokalt med mine egne testkonti, aldrig mod produktion.
2. Jeg ændrer én ting ad gangen i Burp Repeater.
3. Jeg skriver resultatet under testen og fjerner tokens og adgangskoder, før jeg committer.

## Login og registrering (M002, M003)

Kilder: [Password Strength](../ovelser/juice-shop/broken-authentication/password-strength.md), [Reset Jim's Password](../ovelser/juice-shop/broken-authentication/reset-jims-password.md), [Bjoern's Favorite Pet](../ovelser/juice-shop/broken-authentication/bjoerns-favorite-pet.md) og [A07-noterne](authentication.md#miseos-mod-de-samme-tricks)

- [ ] **Brute force af login** (M002, ny)  
  Observation: Der er ingen rate limiting i backend.  
  Test: Send 10 logins med forkert adgangskode mod min egen testkonto i Repeater. Kør derefter en kort ordliste med Intruder. Tjek også, om reverse proxyen på dropletten begrænser noget.  
  Forventet sikker adfærd: Efter få forsøg kommer der en forsinkelse eller `429 Too Many Requests`.  
  Resultat:

- [ ] **Svartid afslører e-mails** (M002, ny)  
  Observation: BCrypt (cost 12) køres kun, når e-mailen findes.  
  Test: Mål svartiden i Repeater for 10 logins med en kendt e-mail og 10 med en ukendt, og beregn gennemsnittet.  
  Forventet sikker adfærd: Ingen tydelig forskel.  
  Resultat:

- [ ] **Registreringen afslører e-mails** (M003, ny)  
  Observation: En eksisterende e-mail giver `409 Conflict` og `A user with this email already exists`.  
  Test: Kør en liste med e-mails mod `POST /auth/register` i Intruder, hvor nogle af dem findes.  
  Forventet sikker adfærd: Samme svar uanset om e-mailen findes, eller en begrundelse for, hvorfor `409` er acceptabel.  
  Resultat:

- [ ] **Svag, men gyldig adgangskode** (M003, ny)  
  Observation: Reglen er 8 tegn, et stort bogstav og et tal. Der er intet tjek mod lækkede adgangskoder.  
  Test: Registrér en testkonto med `Password1`.  
  Forventet sikker adfærd: Afvist, fordi adgangskoden er kendt fra læk. Jeg forventer, at den bliver godtaget i dag.  
  Resultat:

## Skift af adgangskode og e-mail (M079, M080)

Kilde: [Change Bender's Password](../ovelser/juice-shop/broken-authentication/change-benders-password.md)

- [ ] **Uden nuværende adgangskode** (M080, ny)  
  Observation: `UserController.changePassword` afviser et manglende eller tomt `currentPassword`. Testen skal bekræfte, at kontrollen virker.  
  Test: `PATCH /users/<COOK_A>/password` med `currentPassword` fjernet, sat til `null` og sat til `""` (tre forsøg).  
  Forventet sikker adfærd: Alle tre bliver afvist med `Current password cannot be empty`, og den gamle adgangskode virker stadig.  
  Resultat:

- [ ] **Brute force af nuværende adgangskode** (M080, ny)  
  Observation: Der er ingen rate limiting, så et stjålet token kan bruges til at gætte den nuværende adgangskode.  
  Test: Send 10 skift med forkert `currentPassword` til min egen testkonto.  
  Forventet sikker adfærd: Forsinkelse eller `429` efter få forsøg.  
  Resultat:

- [ ] **E-mailskift uden adgangskode** (M079, ny)  
  Observation: `PATCH /users/{id}/email` kræver ikke den nuværende adgangskode.  
  Test: Skift e-mailen på `<COOK_A>` med kun A's token.  
  Forventet sikker adfærd: Afvist uden den nuværende adgangskode. Jeg forventer, at det lykkes i dag.  
  Resultat:

Beslutning:
- [ ] Skal e-mailskift kræve den nuværende adgangskode?

## Tokenvalidering (M074)

Kilder: [Login Bjoern](../ovelser/juice-shop/broken-authentication/login-bjoern.md) og [JWT alg:none](../ovelser/webgoat/a07-identity-auth-failures/jwt-change-vote.md)

Disse forventer jeg består. De dokumenterer den del af tokenvalideringen, der virker.

- [ ] **Uden login** (MISE-02)  
  Test: `GET /users/me` uden `Authorization`.  
  Forventet: `401`.  
  Resultat:

- [ ] **Udløbet token** (MISE-38)  
  Test: `GET /users/me` med et token, der er ældre end `TOKEN_EXPIRE_TIME`.  
  Forventet: `401` med `Token has expired`.  
  Resultat:

- [ ] **Ændret signatur** (M074, ny)  
  Test: `GET /users/me` med et gyldigt token, hvor ét tegn i signaturen er ændret.  
  Forventet: `401`.  
  Resultat:

- [ ] **alg: none** (M074, ny)  
  Test: `GET /users/me` med header `{"alg":"none"}`, payload fra mit eget token og tom signatur. Gentag med `None` og `nOnE`.  
  Forventet: `401` i alle tre tilfælde.  
  Resultat:

Beslutning:
- [ ] Skal algoritmen låses til HS256 med `DefaultJWTProcessor`?

## Gamle tokens efter ændringer på kontoen

Kilder: [GDPR Data Erasure](../ovelser/juice-shop/broken-authentication/gdpr-data-erasure.md), [Admin Section](../ovelser/juice-shop/broken-access-control/admin-section.md) og [JWT-noterne](jwt.md#afvejning-rollen-fra-tokenet-eller-fra-databasen)

Observation for alle tre: `SecurityController.authenticate()` stoler på rollen i tokenet og slår ikke brugeren op i databasen. Et token gælder i 30 minutter.

- [ ] **Token efter skift af adgangskode** (M074, ny)  
  Test: Gem A's token, skift A's adgangskode, og send `GET /users/me` med det gamle token.  
  Forventet sikker adfærd: `401`. Jeg forventer, at tokenet virker i dag.  
  Resultat:

- [ ] **Token efter degradering** (M073, ny)  
  Test: HEAD_CHEF B sætter testkontoen HEAD_CHEF A til `LINE_COOK`. Send `GET /users` med A's gamle token.  
  Forventet sikker adfærd: `403`. Jeg forventer `200` i dag.  
  Resultat:

- [ ] **Token efter sletning** (M081, ny)  
  Test: HEAD_CHEF sletter en testbruger. Send `GET /stations` med den slettede brugers gamle token.  
  Forventet sikker adfærd: `401`.  
  Resultat:

## Sletning af brugere (M081)

Kilde: [GDPR Data Erasure](../ovelser/juice-shop/broken-authentication/gdpr-data-erasure.md)

- [ ] **Hvad sker der med brugerens data?** (M081, ny)  
  Observation: `UserDAO.delete` sletter brugeren helt med `em.remove`, ikke med soft delete som i Juice Shop. Jeg ved ikke, hvad der sker med brugerens råvareanmodninger og retforslag.  
  Test: Opret en testbruger med en råvareanmodning og et retforslag, og lad HEAD_CHEF slette brugeren.  
  Forventet sikker adfærd: En klar regel, hvor data enten bliver slettet eller anonymiseret. Ingen `500` på grund af en fremmednøgle.  
  Resultat:

## Station og andre ID'er i requesten

Kilder: [View Basket](../ovelser/juice-shop/broken-access-control/view-basket.md), [Put product into another basket](../ovelser/juice-shop/broken-access-control/put_product_into_another_shoppingbasket.md) og [Forged Feedback](../ovelser/juice-shop/broken-access-control/forged_feedback.md)

- [ ] **Egen station via profilen** (M076, ny)  
  Observation: `validateUpdateRequest` tjekker kun, at det er ens egen profil (eller HEAD_CHEF). `stationId` fra bodyen bliver sat direkte. At tildele en station via `PATCH /users/{id}/station/{stationId}` (M077) er ellers kun for ledelsen.  
  Test: LINE_COOK A sender `PUT /users/<COOK_A>` med `stationId` for `<STATION_B>`. Hent A bagefter.  
  Forventet sikker adfærd: Stationen er uændret, eller requesten bliver afvist. Afklar reglen først.  
  Resultat:

- [ ] **Følgetest: ret fra fremmed station** (M031, MISE-21)  
  Observation: Lykkes testen ovenfor, kan A måske omgå stationstjekket i `validateDishForIngredientRequest`.  
  Test: Kør MISE-21 igen, efter A har skiftet til `<STATION_B>`.  
  Forventet sikker adfærd: A kan ikke bestille til en ret på en station, A ikke er tildelt af ledelsen.  
  Resultat:

- [ ] **Retforslag til fremmed station** (M024, ny)  
  Observation: `createSuggestion` henter stationen fra `dto.stationId()` og sammenligner ikke med brugerens egen station.  
  Test: LINE_COOK A sender `POST /dish-suggestions` med `stationId` for `<STATION_B>`.  
  Forventet sikker adfærd: Afvist, hvis reglen er, at kokke kun foreslår til egen station. Afklar reglen først.  
  Resultat:

- [ ] **Kontrol: vare fra en anden indkøbsliste** (M049, ny)  
  Observation: `findItemOrThrow` leder kun efter varen i den liste, stien peger på. Jeg forventer, at testen består.  
  Test: SOUS_CHEF sender `PUT /shopping-lists/<LIST_A>/items/<ITEM_FRA_LIST_B>`.  
  Forventet: `404` med `Item not found`, og varen i liste B er uændret.  
  Resultat:

## Eksponerede funktioner

Kilde: [Web3 Sandbox](../ovelser/juice-shop/broken-access-control/web3-sandbox.md)

- [ ] **Route-oversigten** (ny)  
  Observation: `ServerConfig` slår `enableRouteOverview("/routes")` til uden roller. Oversigten viser alle endpoints og deres roller, altså et kort over API'et.  
  Test: `GET /routes` uden `Authorization`.  
  Forventet sikker adfærd: `401` eller `404`. Jeg forventer `200` i dag.  
  Resultat:

## Tokenets indhold

Kilde: [JWT decode](../ovelser/webgoat/a07-identity-auth-failures/jwt-decode-token.md)

- [ ] **Afkod mit eget token**  
  Observation: Tokenet er signeret, ikke krypteret.  
  Test: Kopiér et token fra `localStorage`, og afkod payloaden.  
  Forventet: Kun `sub`, `userId`, `email`, `role`, `iss`, `exp` og `iat`. Ingen adgangskoder eller hemmeligheder.  
  Resultat:

Beslutning:
- [ ] Skal e-mailen stå i tokenet (den står der to gange, i `sub` og `email`), eller er `userId` nok?

## Profilændring fra en fremmed side (M076)

Kilde: [CSRF](../ovelser/juice-shop/broken-access-control/csrf.md)

Observation: miseOS bruger Bearer-tokens fra `localStorage`, ikke cookies, så klassisk CSRF burde ikke virke. CORS har dog `allowCredentials = true`.

- [ ] **Fremmed Origin** (MISE-22, variant)  
  Test: `PUT /users/<COOK_A>` med `Origin: http://evil.example`.  
  Forventet: Svaret har ingen `Access-Control-Allow-Origin` for den origin.  
  Resultat:

- [ ] **Uden Authorization** (MISE-22, variant)  
  Test: Samme request uden `Authorization`, som en fremmed side ville sende den.  
  Forventet: `401`, og profilen er uændret.  
  Resultat:

Beslutning:
- [ ] Skal `allowCredentials = true` fjernes fra CORS i `ServerConfig`, så længe miseOS ikke bruger cookies?

## Dublerede parametre

Kilde: [HTTP Parameter Pollution](../ovelser/webgoat/a07-identity-auth-failures/http-parameter-pollution.md)

- [ ] **Dubleret nøgle i JSON** (MISE-22, variant)  
  Observation: Jackson er ikke sat op til at opdage dublerede nøgler, så den sidste værdi vinder.  
  Test: `PUT /users/<COOK_A>` med body `{"firstName":"Test A","lastName":"Cook","stationId":<STATION_A>,"stationId":<STATION_B>}`.  
  Forventet sikker adfærd: `400`. Jeg forventer, at `<STATION_B>` bliver gemt i dag.  
  Resultat:

- [ ] **Dubleret query-parameter** (M021, ny)  
  Observation: Javalins `ctx.queryParam()` giver den første værdi.  
  Test: `GET /dish-suggestions?stationId=<STATION_A>&stationId=<STATION_B>`.  
  Forventet: Notér, hvilken station listen bliver filtreret på.  
  Resultat:

Beslutning:
- [ ] Skal `STRICT_DUPLICATE_DETECTION` slås til i Jackson, så dublerede nøgler giver `400`?

## Injection

Kilder: [Login Jim](../ovelser/juice-shop/injection/login-jim.md), [Login Bender](../ovelser/juice-shop/injection/login-bender.md) og [GDPR Data Erasure](../ovelser/juice-shop/broken-authentication/gdpr-data-erasure.md)

- [ ] **Sortering** (M021, ny)  
  Observation: Alle queries bruger navngivne parametre. Det eneste sted, hvor tekst sættes sammen, er `ORDER BY` i `DishSuggestionDAO`, og her vælges kolonnen fra en fast liste. Jeg forventer, at testen består.  
  Test: `GET /dish-suggestions?orderBy=name'--`.  
  Forventet: Standardsortering eller `400`. Ingen `500` og ingen SQL-fejl i svaret.  
  Resultat:

## Dækket af testmatrixen

De her idéer fra øvelserne har allerede tests i matrixen, så jeg gentager dem ikke her.

| Øvelse | Idé | Tests i matrixen |
| --- | --- | --- |
| View Basket | Hente andres data ved at skifte ID | MISE-04, MISE-13, MISE-14, MISE-39 |
| Put product into another basket | Ændre eller slette i andres data | MISE-07, MISE-17, MISE-21 |
| Forged Feedback | Ekstra felter i bodyen | MISE-19, MISE-24, MISE-31 |
| Admin Section og 5-Star Feedback | Handlinger for en højere rolle | MISE-08, MISE-10, MISE-25, MISE-26, MISE-34, MISE-36 |
| Login Bjoern | Adgang uden login | MISE-02, MISE-05, MISE-16 |

## Det skal jeg gøre

Ikke tests, men opgaver, der hører til de samme svagheder.

- [ ] Skifte adgangskoderne på testkontiene fra git-historikken og sikre, at de ikke er genbrugt andre steder.
- [ ] Køre gitleaks på hele historikken og overveje at rydde den med `git filter-repo`. Det sidste er kun en ekstra sikring, fordi der allerede kan findes kopier.
- [ ] Indføre rate limiting og dummy-hash ved login og derefter gentage testene under [Login og registrering](#login-og-registrering-m002-m003).
- [ ] Afprøve [kodeidéen med Pwned Passwords](authentication.md#kodeidé-tjek-mod-pwned-passwords-ved-oprettelse) ved registrering og skift af adgangskode.
- [ ] Køre SonarQube eller Semgrep på miseOS og se, hvad der findes af hardkodede hemmeligheder og svag kryptografi.
