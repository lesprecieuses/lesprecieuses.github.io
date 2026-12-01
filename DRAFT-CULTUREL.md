# Brouillon : page Pôle culturel (carrousel "Retours")

Branche : culturel-carrousel-draft (NON publiée, le site vient de main).

Contenu :
- pole-culturel.html : page avec carrousel pleine largeur (liste d'exemples retirée).
- data/retours-culturels.json : 1 carte "Les Précieuses × Le Parlement des Écrivaines Francophones", 21 et 28 novembre 2026. Ici le champ teaser pointe vers la vidéo pour l'aperçu ; sur main il est vide.
- assets/video/10-teaser-parlement.mp4 : teaser reçu le 1er déc. (Melody doit le refaire, NE PAS publier tel quel). Présent uniquement sur cette branche, pas sur main. (Le nom commence par "10-" : l'outil de transfert ajoute ce préfixe ; le renommer via l'éditeur GitHub corrompt le fichier binaire, donc on garde ce nom.)
- assets/img/2-affiche-pef.png : affiche d'origine (PNG).
- L'affiche approuvée par Melody (JPEG, 4-pef-culturel.jpg) est sur main, pas sur cette branche : la récupérer depuis main si besoin.
- .pages.yml : ajoute la collection CMS "Retours culturels" (même version que main).

État sur main (publié le 1er déc. au soir) : pole-culturel.html, data/retours-culturels.json (sans teaser), assets/img/4-pef-culturel.jpg, .pages.yml. Le teaser n'est PAS sur main.

Comportement : le bouton Découvrir n'apparaît que s'il y a un texte, un lien YouTube ou un teaser.
Pour reprendre : travailler sur cette branche ; quand le teaser refait est validé par Melody, remplacer la vidéo, renseigner le champ teaser dans le CMS (ou le JSON) sur main, et remplir les crédits photo.
