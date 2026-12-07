# GitHub Pages voor de koppelingen van Infinite Improbability Drive

Sommige cloudkoppelingen sturen je na het aanmelden terug naar een publiek adres. De app zelf draait enkel op het thuisnetwerk of via VPN (geen open poorten), daarom staan de terugkeerpagina's hier op GitHub Pages. Ze sturen de browser door naar de app; er gaat niets naar deze website zelf.

Deze map is de inhoud van de GitHub Pages-site **pulsingbrain.github.io** (repository `pulsingbrain/pulsingbrain.github.io`). Tesla vraagt de publieke sleutel in de root van het domein, daarom een organisatiesite en geen projectsite.

## Tesla (Fleet API)

- `.well-known/appspecific/com.tesla.3p.public-key.pem`: download die in de app (Instellingen > Tesla > "Download publieke sleutel") en zet hem hier.
- `tesla-callback/index.html`: terugkeerpagina. Stuurt de code van Tesla door naar de app op je thuisnetwerk of VPN; niets verlaat je browser.
- Redirect URI bij Tesla: `https://pulsingbrain.github.io/tesla-callback/`

Controle na publiceren: https://pulsingbrain.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem moet de sleutel tonen.

## SolarEdge (Monitoring API V2)

- `solaredge-callback/index.html`: terugkeerpagina voor het aanmelden bij SolarEdge (OAuth). SolarEdge geeft "state" niet terug, daarom onthoudt deze pagina tijdens het aanmelden het adres van de app in je browser (localStorage). Begin en eindig het aanmelden dus in dezelfde browser.
- Allowed Redirect URL bij je app op developer.solaredge.com: `https://pulsingbrain.github.io/solaredge-callback/`

## Algemeen

- `.nojekyll`: nodig, anders publiceert GitHub Pages de map `.well-known` niet.
- De terugkeerpagina's aanvaarden enkel adressen op het thuisnetwerk of VPN (192.168.x, 10.x, 172.16-31.x, 100.64-127.x, *.local, *.ts.net, ...).
