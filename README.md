# DashboardSquash

Een statisch dashboard voor Tammo en Seger met de stand, het aantal gewonnen games en de uitslagen. De scorevolgorde is overal Tammo – Seger. Er is één uitslag per speeldatum.

## GitHub Pages

1. Zet `index.html` en `scores.json` in de root van een openbare GitHub-repository.
2. Kies bij **Settings → Pages** voor **Deploy from a branch**, selecteer je standaardbranch en **/(root)** en klik op **Save**.
3. Open de gepubliceerde `github.io`-pagina en deel de link.

## Een uitslag toevoegen

Kies **Uitslag toevoegen** en vul de datum, het aantal gewonnen games en het gedeelde wachtwoord in. Je kunt per speler ook het aantal tweeners invullen. Laat het veld leeg als het aantal onbekend is. Nieuwe uitslagen worden door de server gecontroleerd en opgeslagen, waarna ze direct zichtbaar zijn voor bezoekers. In de lokale demo worden nieuwe uitslagen alleen in de browser bewaard.

De eerste vier uitslagen staan ook in `scores.json`. Nieuwe uitslagen worden opgeslagen in de database van de DashboardSquash API.

## Een wedstrijd verwijderen

Kies **Verwijder** bij de datum in de uitslagenlijst. Controleer de wedstrijd en bevestig met het gedeelde wachtwoord. De wedstrijd verdwijnt uit het openbare overzicht en de totalen worden bijgewerkt.
