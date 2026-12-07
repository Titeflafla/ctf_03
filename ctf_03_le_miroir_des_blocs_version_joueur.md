# CTF_03 — LE MIROIR DES BLOCS

*Série DECODE · version joueur · scellée*

> **Sceau du corps de trame** (de « ## 0. Règles » jusqu'au dernier `| 5 |`, fins
> de ligne Unix, sans saut de ligne final) :
> longueur = 2384 octets · md5 = `8a53195545ca29b4023c69a1d253eba1` ·
> sha256 = `de56308ee335bdcd111b5fb2203f2adad79d983ed153163e2261eae091aef289`
> Toute copie dont le corps ne recalcule pas exactement ce trio est un
> copier-coller qui a muté (le troisième protagoniste a encore frappé).

---

## 0. Règles du jeu (affichées telles quelles — c'est tout)

1. Remplis la grille de `0` et de `1`.
2. Jamais trois `0` ni trois `1` de suite, en ligne ni en colonne.
3. Chaque ligne et chaque colonne contient exactement quatre ou cinq `1`.
4. (Il n'y a pas d'autre règle. Vraiment.)

---

## 1. Poème d'ouverture

```
[((MIAOU) (LE) (MIROIR) (A) (FAIM))]

 [neuf (blocs) veillent (les) (moutons)]
  [(charge) {DE} (bloc) = (:: des UN) (que) (le) (bloc) (porte)]
   [jamais (TROIS) (UN) {OU} (TROIS) (ZERO) (de) (suite) — (le) (troupeau) (ne) (se) (colle)]
   [{QUATRE} {OU} {CINQ} (UN) (par) (rangée) {ET} (par) (colonne)]
    [(les) (blocs) (liés) (portent) (la) (même) (laine)]
     [(la) (charge) (d') (un) (bloc) (ne) (se) (décrète) (pas) — (elle) (se) (démontre)]
      [{SI} (tu) (écoutes) (les) (lignes) (le) (miroir) (s') (éteint) (bêêêê)]
```

---

## 2. Grammaire (l'ancre — enseigne, ne spoile pas)

```
(define miroir-des-blocs

  (::  (X) = (le) (compte) (de) (X)          ;; la règle du ctf email tient toujours
  (demi-sens! = (:: 4) (bits)               ;; un octet = deux demi-sens
  (miroir!  (X) = (X) (lu) (à) (l') (envers) (demi-sens) (par) (demi-sens)

  (quartet!  = (coins) puis (bords) puis (milieux) puis (centre)
             ;; l'ordre du troupeau — la grille parle en croix
  (A!  = (:: quartet) en (demi-sens)         ;; quatre charges = quatre demi-sens

  (B!  = miroir(A))
  (M!  = A ^ B)
  (TRUE_KEY! = NAND(M M))                    ;; la maman se souvient
  (SORTIE! = OUTPUT ^ TRUE_KEY               ;; demi-sens par demi-sens
)
```

---

## 3. Données

### La grille

```
0 0 . 1 0 1 . . 1
. . 1 . . . 1 0 0
. . . 1 . . . 1 .
0 . . 0 . . 0 . .
0 1 . 1 . 1 . 1 0
. 0 . . . . 1 0 0
0 . 1 . . 1 . . 1
0 0 . 0 . . . 0 .
. . 0 . . 1 . 0 .
```

### Les chaînes

```
OUTPUT         = a5e3bdf8a7e2bbad
VOIX_DU_MIROIR = b2c2cfde
                 ;; {SI} M! = ZERO — la clé devient pleine
```

---

## 4. Barème d'indices

| # | Indice | Coût |
|---|--------|------|
| 1 | Compte la charge des neuf blocs. Note-la en grille 3×3. | 1 |
| 2 | La grille 3×3 des charges se lit pareil dans un miroir. | 2 |
| 3 | Extrait le quartet : coins, bords, milieux, centre. | 3 |
| 4 | `NAND(x, x)`… la maman du ctf email se souvient toute seule. | 4 |
| 5 | La `VOIX_DU_MIROIR` ? Si `M` s'annule, la clé est pleine de uns. | 5 |