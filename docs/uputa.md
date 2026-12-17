# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj

Ovim uputama objasniti kako, koristeči pandoc, pretvoriti Markdown datoteku u HTML datoteku.

## Preduvjeti

1. Uređivač Markdown dokumenta
2. Pandoc
3. Terminal otvoren u istoj mapi kao dokument

## Koraci

1. Kopirajte ime vašeg Markdown dokumenta.
2. Upišite "cmd" (bez natuknica) u gornjem dijelu file explorera gdje piše putanje mape.
3. Otvorite terminal u istoj mapi kao vaš dokument.
4. Izvedite naredbu `bash pandoc -s <ime_dokumenta> -o <ime_novog_dokumenta>`.
5. Otvorite svoj novi html dokument.

## Očekivani rezultat

```bash
Martin@DESKTOP-KMER88V UCRT64 ~/source/repos/atp-kolokvij/atp-kolokvij/docs
$ pandoc -s uputa.md -o uputa.html

Martin@DESKTOP-KMER88V UCRT64 ~/source/repos/atp-kolokvij/atp-kolokvij/docs
```