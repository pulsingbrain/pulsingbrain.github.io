# GitHub Pages voor de Tesla-koppeling

Tesla vraagt voor de Fleet API een eigen domein met een publieke sleutel, en een terugkeeradres na het aanmelden.
Deze map wordt de inhoud van de GitHub Pages-site **pulsingbrain.github.io** (repository `pulsingbrain/pulsingbrain.github.io`).
De sleutel moet in de root van het domein staan, daarom een organisatiesite en geen projectsite.

Inhoud:

- `.well-known/appspecific/com.tesla.3p.public-key.pem`: download die in de app (Instellingen > Tesla > "Download publieke sleutel") en zet hem hier.
- `tesla-callback/index.html`: terugkeerpagina. Stuurt de code van Tesla door naar de app op je thuisnetwerk of VPN; niets verlaat je browser.
- `.nojekyll`: nodig, anders publiceert GitHub Pages de map `.well-known` niet.

Controle na publiceren: https://pulsingbrain.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem moet de sleutel tonen.
