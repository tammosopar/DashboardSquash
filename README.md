# DashboardSquash

Een statisch dashboard voor Tammo en Seger met de stand, het aantal gewonnen games en de uitslagen. De scorevolgorde is overal Tammo – Seger. Er is één uitslag per speeldatum.

## GitHub Pages

1. Zet `index.html` en `scores.json` in de root van een openbare GitHub-repository.
2. Kies bij **Settings → Pages** voor **Deploy from a branch**, selecteer je standaardbranch en **/(root)** en klik op **Save**.
3. Open de gepubliceerde `github.io`-pagina en deel de link.

## Een uitslag toevoegen

Kies **Uitslag toevoegen**, vul de datum en het aantal gewonnen games in en klik op **Opslaan**. Op GitHub Pages vraagt het dashboard om een GitHub fine-grained personal access token. Geef dit token toegang tot uitsluitend deze repository en zet **Contents** op **Read and write**. GitHub controleert de schrijfrechten en slaat de uitslag op in `scores.json`. Bezoekers zien de update nadat GitHub Pages opnieuw heeft gepubliceerd. De knop werkt ook in de lokale demo, waar nieuwe uitslagen alleen in de browser worden bewaard.

Om een fout in een gepubliceerde uitslag te corrigeren, wijzig je de betreffende regel in `scores.json` op GitHub. Deel het token niet met bezoekers.
