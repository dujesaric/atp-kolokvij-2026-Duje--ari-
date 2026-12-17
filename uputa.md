# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj

Cilj ove upute je pretvoriti postojeću Markdown datoteku u samostalni HTML dokument pomoću alata Pandoc.

## Preduvjeti

* Instaliran alat Pandoc na računalu.
* Instaliran uređivač teksta poput VS Codea.
* Postojeća ulazna Markdown datoteka (npr. `docs/uputa.md`).

## Koraci

1. Otvorite terminal unutar VS Codea.
2. Pozicionirajte se u korijensku mapu projekta `atp-kolokvij-2026`.
3. Pokrenite naredbu za pretvorbu Markdown datoteke u samostalni HTML dokument:

```bash
pandoc uputa.md -s -o uputa.html