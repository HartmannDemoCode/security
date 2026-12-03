# Authentication Bypass – 2FA sikkerhedsspørgsmål

**Kategori:** Identity & Auth Failure – A07 (Authentication Bypasses)
**Dato:** 2026-12-02
**Miljø:** WebGoat i Docker (`http://127.0.0.1:8081/WebGoat`), Burp Suite med Repeater
**Status:** Løst

## Mål

Komme forbi en 2FA-lignende verifikation baseret på sikkerhedsspørgsmål, uden at kende de rigtige svar. Opgaven er inspireret af et rigtigt PayPal-bug fra 2016, hvor en forsker kom forbi samme type verifikation ved at fjerne parametrene fra requesten i stedet for at gætte svarene.

## Fremgangsmåde

Jeg prøvede først den oprindelige PayPal-teknik: fjerne begge svar-parametre helt fra requesten. Det virkede ikke her — serveren krævede, at der var præcis to parametre med "secQuestion" i navnet, uanset om de havde et svar i sig.

I stedet fandt jeg en anden vej: serveren tjekker kun, om et svar er korrekt, når parameteren hedder *præcis* det, den forventer. Den tæller bare, om der er to parametre, der indeholder ordet "secQuestion" i navnet, og tjekker kun indholdet af dem, der matcher de forventede navne nøjagtigt.

Så jeg lod det ene spørgsmåls-parameter stå med sit rigtige navn og det korrekte svar, men omdøbte det andet spørgsmåls-parameter til et navn, der stadig indeholdt "secQuestion", men ikke var det navn, serveren faktisk tjekkede efter. På den måde talte serveren stadig to spørgsmål, men validerede kun det ene — og lod det andet passere uden at kende svaret.

## Resultat og bevis

Serveren accepterede verifikationen, og opgaven blev markeret som løst.

## Det jeg lærte

Der er to forskellige måder at omgå den samme slags kontrol: at fjerne data helt (den oprindelige PayPal-metode) eller at beholde data, men under et andet navn, så den tæller med, men ikke bliver tjekket. Begge bunder i den samme fejl — serveren stoler på navnet på en parameter i stedet for at sikre, at alle forventede svar faktisk er blevet valideret.
