---
name: nail-tryon-realism
description: Techniques for realistic virtual nail try-on (nail polish, nail art, extensions) on a photo or live camera. Use when rendering nails on a hand photo, recolouring nails, adding gloss, matte, glitter or chrome finishes, or building a camera try-on, and when nails look flat, painted-on or swollen.
---

# Essayage d'ongles réaliste

Notes tirées de virtual-nail-tryon, manicure-tryon, try-it-on (MIT), MakeML-Nails (copies sur github.com/tyaz3113) et de l'article Banuba « Nail Polish Try-On » (arXiv:1906.02222). virtual-nail-tryon et manicure-tryon n'ont pas de licence : reprenez leurs idées, pas leur code.

## Règle d'or : la lumière vient de la photo

Un ongle paraît faux quand la lumière est inventée. Partout où la photo contient déjà un ongle :
1. Passez la photo en LAB. Gardez la luminance L de l'ongle d'origine, recentrée : `L_new = L_cible + (L - moyenne_L_ongle) * 0.45`. Remplacez a et b par la teinte voulue.
2. Extrayez les reflets d'origine (pixels où L > ~195), adoucissez-les (flou de 2 à 3 px), puis rajoutez-les par-dessus. Gain selon la finition : laqué 1.5, métallisé 2.2, mat 0.2.
3. Adoucissez le masque de 3 à 5 px pour un raccord net avec la peau à la cuticule, puis fondez avec une opacité de 0.92 à 0.98.
4. Retirez d'abord ce qui fausserait la luminance : un bord blanc de French, des strass ou un motif sur l'ongle d'origine. Nettoyez-les avant, ou excluez-les du calcul de la moyenne.

## Là où la photo n'a pas d'information (rallonges, formes longues)

- Calculez la lumière : carte de hauteur = bombé transversal (cylindre) × bords arrondis (masque flouté). On en tire des normales, puis :
  - un éclairage diffuse doux ;
  - deux bandes de softbox à bords nets, qui donnent les longs reflets dans la longueur ;
  - un liseré de Fresnel sur les bords ;
  - une ombre plus marquée à la cuticule.
- Paillettes : une facette par cellule de ~1 px de vernis, chacune orientée au hasard, avec un reflet très pointu (puissance ~24). Seules quelques facettes scintillent.
- Mat : pas de bandes nettes, juste un voile large et faible.
- Chrome : reflets forts et contrastés et un Fresnel marqué.
- Gardez des flancs parallèles après le bout du doigt (la largeur du lit de l'ongle). Ne recopiez jamais l'évasement des capsules d'origine.
- Banuba : prolongez légèrement le masque vers la pointe pour cacher le bord libre clair de l'ongle naturel.

## Placement

- Une photo fixe se calibre à la main, avec un maillage affine par morceaux par ongle. C'est plus précis qu'un modèle.
- Pour une photo envoyée par la cliente ou la caméra : MediaPipe Hands donne les repères des doigts, puis un modèle de segmentation des ongles (U-Net, ou selfie multiclass pour la peau) trouve le contour. Ensuite, homographie pour plaquer les motifs, avec un roulement cylindrique sur les bords.
- Pour la caméra en direct dans le navigateur : try-it-on (MIT, MediaPipe + WebGL).

## Vérification

Comparez toujours avec la photo d'origine, au même cadrage et côte à côte. Les ongles ne doivent pas dépasser la largeur du doigt. Les reflets doivent être nets et suivre la longueur de l'ongle. Aucun liseré sombre ne doit faire « dessiné ».
