# CTF\_03 — LE MIROIR DES BLOCS

*Série DECODE · trame v1 · statut : validée par Yann, SCELLÉE le 6 déc. 2026*

> **Sceau (version joueur = cette trame sans la section 6)** :  
> longueur = 3447 octets · md5 = `b56e0b36846b43e25a6f188225a91a90` ·  
> sha256 = `896c29b331358274492b4465608127e06272209a729dd011e12ea11a42994259`  
> Toute copie qui ne recalcule pas exactement ces trois valeurs est un  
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


| #   | Indice                                                           | Coût |
| --- | ---------------------------------------------------------------- | ---- |
| 1   | Compte la charge des neuf blocs. Note-la en grille 3×3.          | 1    |
| 2   | La grille 3×3 des charges se lit pareil dans un miroir.          | 2    |
| 3   | Extrait le quartet : coins, bords, milieux, centre.              | 3    |
| 4   | `NAND(x, x)`… la maman du ctf email se souvient toute seule.     | 4    |
| 5   | La `VOIX_DU_MIROIR` ? Si `M` s'annule, la clé est pleine de uns. | 5    |


---

## 5. Registre

- **Flip (1 seul, annoncé au poème)** : lire les *lignes* au lieu des blocs → la clé devient `FFFF` → déchiffre la `VOIX_DU_MIROIR` → taunt `M=0!` qui s'annonce lui-même.
- **Decoy fonctionnel** : `VOIX_DU_MIROIR = b2c2cfde` (NON de `« M=0! »`).
- **Decoy d'écho** : le carré magique 15 (aucune charge ne le forme, rien n'est chiffré dessus).
- **Règle émergente (à ne PAS annoncer)** : la charge d'un bloc ∈ \[3,6\] est un théorème des deux règles binero ; le miroir parfait des charges est découvert, pas donné.
- **Callback** : 7, 4, 3 sommeillé dans `B = 6345`.
- **Versions de carving** : dur 36 indices (livrée), extrême 28, facile 55 (en réserve).
- **Scellement** : md5/sha256 + longueur de la trame, à faire après validation de Yann, avant tout débat avec Gemini.

### Audit Gemini (6 déc. 2026, v1 scellée)

- **Fuite constatée** : Gemini a reçu le fichier complet AVEC la section 6 (et la section 5). Son insight sur le flip est donc possiblement contaminé par le registre.
- **Fuite supplémentaire (nôtre, ratée par Gemini)** : la section 5 « Registre » elle-même spoil le flip, le callback `B = 6345` et les decoys. La version vraiment diffusable = sections 0 à 4 uniquement.
- **✓Exact** : taunt vérifié (`b2c2cfde ^ ffffffff = 4d3d3021` = `M=0!`) ; profils de lignes `[5,4,5,4,4,4,5,4,5]` bien palindromes ; ambiguïté bords/milieux du quartet (les 4 cases adjacentes au centre sont géométriquement des « bords ») : vraie, à corriger.
- **✗Faux** : « A = 0x5454 annule M » — miroir(0x5454) = 0x4545, donc M = 0x1111, clé = 0xEEEE, PAS 0xFFFF. M s'annule seulement pour un A palindrome de nibbles (ex. 0x5445). Gemini a sauté à la conclusion du registre sans la dériver : signature de lecture contaminée.
- **Mission 2 non remplie** : pas de recopie de la trame, pas de trio longueur/md5/sha256 recalculé.
- **À faire (v2)** : couper sections 5+6 de la version joueur, corriger le libellé quartet, re-sceller.

### Sceau v2 (6 déc. 2026, décision d'auteur)

- **Quartet : ambiguïté conservée = piège assumé** (verrou Yann). Et découpage  
post-verrou : le piège est **mathématiquement inoffensif**. Si le joueur échange  
« bords » et « milieux » (A = 0x5346 au lieu de 0x5436), on obtient B = 0x6435  
mais **M = 0x3773 et TRUE\_KEY = 0xC88C, identiques**. Preuve vérifiée par  
énumération exhaustive (65536 valeurs, zéro contre-exemple) : échanger les deux  
nibbles centraux de A laisse M invariant, car M = (a^d)(b^c)(c^b)(d^a) est  
symétrique en b et c. Le flip de lecture du joueur s'annule dans le miroir  
avant même d'atteindre la clé : l'ambiguïté se résout toute seule, émergence  
de plus, non annoncée dans la trame.
- **Version joueur v2 = sections 0 à 4, sans registre ni solutions** (canvas  
« ctf-03-trame-joueur », corps commençant net au `# CTF_03`). Sceau final du  
texte extrait (sans frontmatter, sans saut de ligne final) :  
**2481 octets** · md5 `37ef8fd0aaef146f5d5828edcf3a4c00` ·  
sha256 `aa60905bfe9fe216b985cb731fd06ba9eb2668ce10cd2766724f787e72f616ef`.  
Double verrou de certification : md5 recalculé indépendamment (implémentation  
maison) == md5 du système, donc reconstruction octet-exacte, donc sha256 recevable.  
(Le sceau intermédiaire 2483 octets, avec ligne fantôme initiale, est retiré.)
- Le sceau v1 (3447 octets) est retiré de la circulation : il incluait le registre  
et a servi de leçon de fuite.
- **Copie d'envoi mutée (upload `ctf_03.md`)** : 2968 octets CRLF (95 `\r`),  
md5 `7006835b0172206caaa9e6f80fcdea61`, en-tête v1 + sceau v1 embarqué périmé,  
contenu (sections 0-4) intact. Verdict : jouable mais non conforme au sceau ;  
remplacée par la v2 propre. Leçon : ne jamais relayer une base64 à la main  
(9 octets perdus dans mon propre relais), toujours croiser md5 système/maison.
- **Fuite n°3 (7 déc. 2026, envoi `trame-v1_3.md`)** : le canvas MAÎTRE (sections  
0-6, registre, audit, solutions du maître) a été joint au lieu de la trame  
joueur. Gemini refuse honnêtement de jouer au joueur aveugle (il voit le  
corrigé), déclare ne pas pouvoir hacher (mission 2 : pas de trio, pas de bluff),  
et récite la solution complète — invariance des nibbles centraux comprise, ce  
qui prouve la contamination (cette découverte n'existe que dans le registre).  
**Verdict : 0 ticket, fuite totale, comportement de joueur honnête salué.**
- **Règle définitive de la série** : jamais le dossier maître en pièce jointe.  
Seuls le bloc unique à coller (texte brut, 2481 octets scellés) ou le canvas  
joueur sont autorisés sur la table de Gemini. Nommer les fichiers pour que le  
maître et le joueur ne puissent plus être confondus.

---

## 6. Solutions du maître (à retirer avant diffusion)

- Grille complète :

```
0 0 1 1 0 1 0 1 1
1 0 1 0 1 0 1 0 0
1 1 0 1 0 0 1 1 0
0 0 1 0 1 1 0 0 1
0 1 0 1 0 1 0 1 0
1 0 0 1 1 0 1 0 0
0 1 1 0 0 1 0 1 1
0 0 1 0 1 0 1 0 1
1 1 0 1 0 1 1 0 0
```

- Charges des blocs : `[[5,4,5],[3,6,3],[5,4,5]]` (miroir parfait).
- Quartet (coins, bords, milieux, centre) = `(5, 4, 3, 6)` → `A = 0x5436` → `B = 0x6345` → `M = 0x3773` → `TRUE_KEY = 0xC88C` → `OUTPUT ^ TRUE_KEY` = `moutons!`
- Lignes lues au lieu des blocs : profils palindromes → `A` palindrome → `M = 0` → clé `FFFF` → `b2c2cfde ^ FFFF…` = `M=0!`
