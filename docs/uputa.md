# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj

Ovim uputama objasniti kako, koristeči pandoc, pretvoriti Markdown datoteku u HTML datoteku.

## Preduvjeti

1. Uređivač Markdown dokumenta
2. Pandoc
3. Terminal otvoren u istoj mapi kao dokument

## Koraci

1. Skinite pandoc.
2. Otvorite start i upišite "Environment variables" (ovisi o jeziku)
3. Uredite PATH varijablu da sadrži putanje gdje ste skinuli pandoc.
4. Kopirajte ime vašeg Markdown dokumenta.
5. Upišite "cmd" (bez natuknica) u gornjem dijelu file explorera gdje piše putanje mape.
6. Otvorite terminal u istoj mapi kao vaš dokument.
7. Izvedite naredbu `bash pandoc -s <ime_dokumenta> -o <ime_novog_dokumenta>`.
8. Otvorite svoj novi html dokument.

## Očekivani rezultat

```bash
Martin@DESKTOP-KMER88V UCRT64 ~/source/repos/atp-kolokvij/atp-kolokvij/docs
$ pandoc -s uputa.md -o uputa.html

Martin@DESKTOP-KMER88V UCRT64 ~/source/repos/atp-kolokvij/atp-kolokvij/docs
```