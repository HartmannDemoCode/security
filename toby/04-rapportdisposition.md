# Plan for rapporten

Rapporten skal fylde 8–12 normalsider og afleveres den 9. december 2026 kl. 10.00. Jeg regner med cirka 10 normalsider. Jeg vil kontrollere formalia og den præcise sideberegning mod underviserens `report_format.md` og `report_content.md` inden aflevering.

## 1. Indledning og problemformulering (ca. 1 side)

Kort introduktion til MemberSystem, hvorfor jeg har valgt systemet, og hvad jeg ønsker at undersøge. Her vil jeg også beskrive projektets afgrænsning.

## 2. Teori og trusselsmodel (ca. 2 sider)

Forklare de sikkerhedsbegreber, der er relevante for projektet: autentifikation, autorisation, JWT, brugerroller og adgangskontrol i API'er, herunder BOLA/IDOR. Beskrive systemets opbygning og min trusselsmodel med udgangspunkt i OWASP. Inddrage feedback, hvis jeg har fået den.

## 3. Metode og testmiljø (ca. 1 side)

Beskrive, hvordan jeg har arbejdet med kodeanalyse og praktiske tests. Forklare hvordan jeg har brugt Codex som hjælp, hvordan det lokale miljø er sat op, og hvordan jeg bruger Burp Suite. Her vil jeg også forklare, hvordan jeg dokumenterer resultater og undgår at påvirke produktionssystemet.

## 4. Sikkerhedsfund og praktiske tests (ca. 2 sider)

Gennemgå de vigtigste problemer, jeg har undersøgt. For hvert problem vil jeg forklare, hvad jeg fandt i koden, hvordan jeg testede det, hvad resultatet blev, og hvor alvorligt problemet er. Jeg vil også nævne tests, hvor systemet beskyttede data som forventet.

## 5. Forbedringer og gentest (ca. 2 sider)

Beskrive de ændringer, jeg eventuelt har lavet, og hvorfor jeg har valgt dem. Vise forskellen på testresultatet før og efter rettelsen samt kontrollere, at de normale funktioner stadig virker. Hvis en hypotese ikke kan bekræftes, vil jeg forklare det frem for at præsentere en rettelse som nødvendig.

## 6. Diskussion og refleksion (ca. 1–1½ side)

Diskutere, hvad jeg har lært, hvad min metode kan og ikke kan vise, og hvad jeg ville arbejde videre med, hvis jeg havde mere tid. Her kan jeg også diskutere alternative løsninger til håndtering af JWT og aktuelle rettigheder samt de sikkerhedsområder, jeg har fravalgt.

## 7. Konklusion (ca. ½ side)

Besvare problemformuleringen ud fra de faktiske resultater. Hvad har jeg fundet ud af om systemets sikkerhed, og hvad har eventuelle ændringer forbedret?

## Kilder og bilag

Jeg vil bruge relevante OWASP-kilder, dokumentation for de teknologier og værktøjer, jeg anvender, samt beskrive min brug af Codex. De tekniske analysefiler, testjournal, relevante kodeudsnit, før/efter-ændringer, screenshots og eventuel feedback kan bruges som bilag. De skal kunne kobles til den undersøgte kodeversion.

Inden aflevering vil jeg kontrollere, at rapporten følger underviserens skabeloner, at alle resultater er dokumenteret, at kilder og bilag kan åbnes, og at der ikke er passwords, tokens eller personoplysninger i materialet. Manglende tests eller feedback skal fremgå tydeligt.
