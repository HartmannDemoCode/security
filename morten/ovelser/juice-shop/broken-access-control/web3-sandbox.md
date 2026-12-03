# Web3 Sandbox (⭐⭐)

**Kategori:** Security Misconfiguration – A02 (ligger under Broken Access Control i Juice Shop)  
**Dato:** 2026-11-21  
**Miljø:** OWASP Juice Shop i Docker, Chrome DevTools, Burp Suite Community  
**Status:** Løst  
**Tidsforbrug:** ca. 10-15 min

## Mål

Finde en code sandbox, der ved en fejl er eksponeret, og som gør det muligt at skrive, kompilere og deploye smart contracts direkte i browseren.

## Forventet adgangsregel

Et værktøj til udvikling og deployment af smart contracts må ikke være tilgængeligt for almindelige brugere i produktion, medmindre det er meningen. Udviklingsværktøjer skal være beskyttet eller fjernet fra den offentlige brugerflade.

## Fremgangsmåde

1. Jeg åbnede DevTools med `F12` og gik ind under Sources.
2. Jeg brugte `Ctrl + Shift + F` til at søge i JavaScript-filerne.
3. Jeg ledte efter referencer til en Web3 Sandbox eller en funktion til at skrive og deploye smart contracts.
4. Jeg fandt en side med en Contract Editor, hvor man kan skrive Solidity-kode.
5. Siden havde funktioner til at vælge compiler-version, kompilere, deploye og kalde contracts.

Blindgyder: Jeg ledte først efter funktionen i den almindelige brugerflade, men det var ikke tydeligt, hvor den lå. Sporet fandt jeg i JavaScript-filerne.

## Request

Jeg har ikke en bestemt HTTP-request til denne opgave. Den blev løst ved at finde og åbne sandboxen i frontenden, så jeg indsætter ikke en opdigtet request.

## Resultat og bevis

Jeg fandt Web3 Code Sandbox med:

- en Contract Editor til Solidity-kode
- valg af compiler-version
- kompilering og deployment af smart contracts
- kald af funktioner i de deployede contracts

Eksempel på en kontrakt i editoren:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.14;

contract HelloWorld {
    function get() public pure returns (string memory) {
        return 'Hello Contracts';
    }
}
```

Det viser, at sandboxen var tilgængelig fra applikationens frontend.

## Manglende kontrol

Applikationen eksponerede en udviklingsfunktion, som ikke burde være offentlig i produktion. Det er mere en konfigurationsfejl end en klassisk adgangskontrolfejl.

## Konsekvens

En bruger kan få adgang til udviklingsfunktioner, der ikke er beregnet til almindelige brugere. Hvis sandboxen er koblet til en rigtig blockchain, kan deployment og kald koste noget af værdi.

## Rettelse

- Fjern udviklingsværktøjer fra produktionsversionen.
- Begræns adgangen til interne udviklingsmiljøer.
- Brug adgangskontrol på serveren, hvis funktionen kun skal være for bestemte brugere.

## Overførsel til miseOS

Det ved jeg fra koden:
- `ServerConfig` slår Javalins route-oversigt til med `enableRouteOverview("/routes")` uden roller. Den viser alle endpoints og deres roller, altså et kort over API'et. Det er samme slags fejl: et udviklerværktøj, der er med i produktion.

Testen står i [idélisten](../../../emner/miseos-testliste.md#eksponerede-funktioner).

## Det jeg lærte

Frontendens JavaScript kan indeholde spor til funktioner, der ikke er synlige i brugerfladen. Med `Ctrl + Shift + F` kan jeg søge på tværs af filerne. En skjult funktion er ikke det samme som en beskyttet funktion.
