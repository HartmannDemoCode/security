# View Basket (⭐⭐)

**Kategori:** Broken Access Control – A01 (IDOR)  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 10 min

## Mål

Undersøge, om jeg kan se en anden brugers indkøbskurv ved at ændre basket-ID'et i en request.

## Forventet adgangsregel

En bruger må kun kunne se sin egen indkøbskurv. Serveren skal kontrollere, at kurven tilhører den bruger, der er logget ind.

## Fremgangsmåde

1. Jeg åbnede Burp Suite → Proxy → HTTP history.
2. Jeg fandt requesten, der blev sendt, da jeg åbnede View Basket.
3. Jeg sendte requesten til Repeater.
4. Jeg ændrede basket-ID'et i URL'en fra `6` til `4`.
5. Jeg sendte requesten igen og fik `200 OK`.

## Request

Min egen kurv er `6`. Ændret request:

```http
GET /rest/basket/4 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <token>
```

Svar (kun det relevante):

```json
{
  "status": "success",
  "data": {
    "id": 4,
    "UserId": 11,
    "Products": [
      {
        "id": 4,
        "name": "Raspberry Juice (1000ml)",
        "BasketItem": {
          "ProductId": 4,
          "BasketId": 4,
          "quantity": 2
        }
      }
    ]
  }
}
```

## Resultat og bevis

Serveren returnerede indholdet af kurv `4` med `200 OK`. Mit token tilhørte bruger `26`, mens svaret viste `UserId: 11`. Jeg kunne altså hente en anden brugers kurv, og opgaven blev løst.

## Manglende kontrol

Serveren kontrollerede ikke, om den indloggede bruger ejede den kurv, der blev spurgt efter. Fejlen er horisontal: en bruger får adgang til data, der tilhører en anden bruger på samme rettighedsniveau.

## Konsekvens

En angriber kan skifte basket-ID'et og se andre brugeres indkøbskurve. Det kan afsløre, hvad de køber.

## Rettelse

Serveren skal kontrollere ejerskabet af kurven ved hvert opslag. Den må ikke stole på basket-ID'et fra klienten alene.

## Overførsel til miseOS

Det ved jeg fra koden:
- Råvareanmodninger tjekker ejerskab ved læsning, ændring og sletning, og listen bliver filtreret på opretteren for en LINE_COOK (`IngredientRequestService`).
- Takeaway-ordrer tjekker, at ordren tilhører kunden (`validateOrderIdIsCustomers`).

Den vandrette adgangskontrol er dækket af MISE-04, MISE-13, MISE-14 og MISE-39 i testmatrixen.

## Det jeg lærte

Jeg lærte at finde requests i Burp Proxy og sende dem til Repeater. Ved kun at ændre basket-ID'et kunne jeg hente en anden brugers kurv. Serveren skal kontrollere ejerskab, ikke kun om brugeren er logget ind.
