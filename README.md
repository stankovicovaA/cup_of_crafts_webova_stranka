# CUP of CRAFTS

Webová prezentácia **CUP of CRAFTS**, kreatívnej kaviarne, ktorá spája kávu, voľné tvorenie, skupinové aktivity a workshopy s lektorom.

Projekt vznikol ako web na študijné účely pre predmet Návrh a tvorba webových stránok.

## O stránke

CUP of CRAFTS ponúka návštevníkom miesto, kde si môžu oddýchnuť pri káve a vytvoriť si vlastný produkt. Web predstavuje ponuku kaviarne, možnosti tvorenia, pripravované workshopy, cenník, kontakt a rezervačný formulár.

## Podstránky

| Súbor | Obsah |
| --- | --- |
| `index.html` | Úvod, predstavenie kreatívnej kaviarne, hlavné služby a odkazy na podstránky. |
| `tvorenie.html` | Voľné aj skupinové tvorenie, postup návštevy a cenník. |
| `workshopy.html` | Ponuka workshopov, harmonogram a fotogaléria. |
| `kaviaren.html` | Ponuka nápojov, občerstvenia a cenník kaviarne. |
| `kontakt.html` | Kontaktné údaje, mapa, otváracie hodiny a formulár na rezerváciu. |

## Technické riešenie

- HTML5 – obsah a štruktúra stránok
- CSS – vizuálny štýl, rozloženie a responzívne zobrazenie
- JavaScript – mobilná navigácia, vyhľadávanie a kontrola rezervačného formulára
- Obrázky a grafiky – priečinok `img/`
- Projektová dokumentácia – priečinok `docs/`

Web je statický a nevyžaduje inštaláciu závislostí ani build procesu. Rezervačný formulár overí zadané údaje a následne údaje predvyplní do e-mailovej správy pre adresu `cupofcrafts@gmail.com`.

## Spustenie

Najjednoduchšie je spustiť súbor `index.html` priamo v prehliadači. Pre lokálny webový server môžeš v priečinku projektu použiť:

```bash
python3 -m http.server 8000
```

Následne otvor `http://localhost:8000`.

## Responzívnosť a prístupnosť

Stránky sú pripravené pre počítače, tablety aj mobilné zariadenia. Navigácia, formulárové polia, tlačidlá a stavové správy sú doplnené o základné prvky dostupnosti, vrátane popisov prvkov, viditeľného fokusu a označenia aktuálnej navigácie.

## Dokumentácia

- `docs/zadanie-webu.md` – cieľ, publikum, požiadavky a obsah stránok
- `docs/style-guide.md` – farby, typografia, komponenty a responzívne správanie
