# Ariane 6 bêta 2 (build `050cb2cd`), 25/11 : lot des parties 0, 2 et 25 à 42

Export du 25/11 à 17:02 (Paris, `16-02-19` UTC), 33 archives (`ariane-lot-2026-11-25T16-02-19-volume01-sur33.zip` à `volume33-sur33.zip`), **vérifiées intègres** (`unzip -t`, 33 sur 33) ; `SHA256SUMS` couvre les 33 archives.

## Ce que porte la collection
- `volume01` : instantanés de la liste d'ESV (parties 2 et 32 à 42) et verts à contrôler de la partie 2 ; `CONTENU.txt` liste les 22 départs de parties.
- `volume02` : le journal (`ariane-journal-v4-*.json`, 166 Mo).
- `volume03` et suivants : diagnostic GCV1 et segments de nuages (`ariane-gcv1-corpus-…-segNN.json`).

## Mesuré (`tools/bilan-lot.cjs` de `ariane6`, ÉTABLI)
- Du 25/11 07:53 au 16:02 UTC (8 h 9 min), parties 0, 2, 25 à 42.
- **1 406 cuts validés, 87 différés : 5,8 % des cibles.** Lecture Rust 12 966 sur 12 966, aucun repli. Aucun SKIP envoyé (`skipCommandSent` faux sur les 87 différés).
- **Partie 2 : 66 des 87 différés** (471 validés), en paquets entre les cuts 205 et 486, puis 818-821, 1536-1537, 2406-2463. **Les 21 autres parties : 21 différés sur 956 cibles (2,2 %).**
- Relecture : environ 1 900 cuts relus, 163 corrigés ; un passage avec 10 refus sur 177 ; un passage arrêté en erreur après 309 cuts sur 766.
- Build `050cb2cd` = bêta 2 : ni le SKIP borné (bêta 3) ni les verts des trous de grappe (bêta 4) n'ont tourné.

## Usage
Corpus de CH-161 (D-385 : SKIP en cœur d'ADV pendant le lot, mesure seule). `raw/` est immuable. Aucune donnée de terrain ne sort de ce dépôt vers `banane`.
