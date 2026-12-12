# DGX installeren

Dit programma stelt Claude Code en Claude Desktop zo in dat ze het model op de DGX van Aerolytics gebruiken. Download het bestand voor je computer en open het.

[English version](README.en.md)

## macOS

[Download voor Mac](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-mac.zip)

1. Open de zip en dubbelklik op `dgx-installeren.command`.
2. Zegt je Mac dat het bestand "niet kan worden geopend"? Open Systeeminstellingen, dan Privacy en beveiliging, en klik op "Open toch".

## Windows

[Download voor Windows](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-windows.cmd)

1. Zegt Edge dat het bestand "wordt niet vaak gedownload"? Kies "Behouden".
2. Open het bestand. Zegt Windows "Windows heeft uw pc beveiligd"? Klik op "Meer informatie" en daarna op "Toch uitvoeren".

## Linux

[Download voor Linux](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-linux.sh)

1. Rechtsklik op het bestand en kies Eigenschappen.
2. Zet "Uitvoeren als programma toestaan" aan.
3. Dubbelklik op het bestand en kies "Uitvoeren".

## Claude-app instellen

Het programma zet het bestand `.dgx/dgx-claude-desktop.json` in je thuismap. Daarmee stel je de Claude-app één keer in. De menu's staan in de taal van de app; de Nederlandse namen staan tussen haakjes.

1. Klik op Help, Troubleshooting (Probleemoplossing), Enable Developer Mode (Schakel ontwikkelaarsmodus in). De app start opnieuw.
2. Klik op Developer (Ontwikkelaar), Configure Third-Party Inference... (Configureer inferentie van derden...).
3. Klik rechtsboven op "Default", kies Import configuration... en kies het bestand hierboven.
4. Klik op Apply Changes. De app start opnieuw en gebruikt nu ons model.
5. Zie je "Welcome to Claude"? Kies "Sign in with your organization", nooit "Sign in with Claude.ai".

## Claude op je telefoon (Happy)

Met Happy volg en stuur je vanaf je telefoon een Claude-sessie die op je computer draait. Het programma installeert Happy op je computer. Op je telefoon heb je de Happy-app nodig, voor iPhone of Android (https://happy.engineering).

1. Typ in de terminal `dgx-happy` in plaats van `dgx`.
2. De eerste keer vraagt Happy hoe je wilt inloggen. Kies "Mobile App" en scan de QR-code met de Happy-app.
3. De sessie staat nu in de app. Wat je daar typt, voert Claude uit op je computer. Die moet dus aan blijven.

Een sessie die je met `dgx` startte, kan Happy niet overnemen terwijl ze loopt. Stop ze met twee keer Ctrl+C en typ in dezelfde map `dgx-happy --continue`. Het gesprek gaat dan verder, ook op je telefoon. Wil je een ouder gesprek, gebruik dan de code die Claude bij het stoppen toont: `dgx-happy --resume <code>`.

## VS Code

Je hebt VS Code niet nodig. Wil je het op Windows gebruiken, installeer het dan met de "User Installer" van https://code.visualstudio.com/download en draai het programma daarna opnieuw.

## Outlook

Claude kan je mail, agenda en contacten lezen. Het kan niets versturen, wijzigen of wissen.

1. Het programma heeft een stap "Outlook". Daarin opent een Microsoft-venster in je browser per account: "aerolytics" en voor sommige collega's ook "dronecollege". Meld je aan met het account dat het venster noemt. Het programma wacht maximaal 15 minuten.
2. Lukt het aanmelden niet? Het programma gaat gewoon door. Draai het later opnieuw.
3. Gebruik het met `dgx`, `dgx-happy`, het VS Code-profiel `DGX` en de Claude-app. Een sessie die je op je telefoon start in de Happy-app heeft nog geen Outlook. Vraag bijvoorbeeld: "Wat zijn mijn drie nieuwste mails?".
4. Sluit de Claude-app na de installatie helemaal af en open haar opnieuw. De app vraagt één keer per Outlook-hulpmiddel om toestemming. Kies "Always allow" (Altijd toestaan).
5. Had je DGX al? Draai het nieuwe programma één keer, dan krijg je Outlook ook.

Let op: heeft Claude net mail gelezen, keur dan geen onverwachte webaanvraag of opdracht goed. Een mail kan tekst bevatten die Claude probeert te laten uitvoeren.

## Bijwerken en hulp

Draai het programma opnieuw om bij te werken. Je gewone `claude` blijft werken met je eigen Anthropic-account. Lukt iets niet, vraag het dan aan Stijn.
