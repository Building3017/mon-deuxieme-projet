# Design system — Charbonnier

## Source des valeurs
Couleurs, espacements, arrondis et styles de texte sont définis dans Figma
(variables + styles), à lire via le MCP.
- Créer une variable CSS pour chaque variable Figma, avec le même nom.
- Ne jamais écrire une valeur en dur (hex, px) si une variable existe.
- Utiliser les variables de rôle (bg-page, text, accent, on-accent, nav-bg,
  accent-hover), jamais les couleurs de base (White, Red…).

## Technologie
Astro. Composants dans src/components, polices dans public/fonts (WOFF2).

## Responsive
- Desktop uniquement. Maquette de référence : 1512 px.
- Largeurs supportées : 1280 à 2560 px.
- Marge de page : variable page-margin, fixe quelle que soit la largeur.

## Hero
- Hauteur : 100vh, minimum 700 px.
- Disposition verticale space-between : header en haut, portrait au milieu,
  footer (taglines + nom) en bas. Pas d'espace fixe entre eux.

## Header (header_row)
- Grille 3 colonnes : 1fr auto 1fr.
- Nav centrée sur la page, méta (heure + e-mail) alignée à droite.
- header_spacer sert uniquement à équilibrer : pas de div vide en CSS.

## Titre CHARBONNIER (style display/hero)
- Taille fluide : 13.47cqw, calculée sur la largeur du conteneur
  hero_name_wrap (container-type: inline-size).
- Minimum 135 px, maximum 342 px.
- Remplit toute la largeur du conteneur, ne passe jamais à la ligne.

## Portrait
- Centré horizontalement, recadré comme dans Figma (ratio 4:3, 400 × 300 à 1512 px).
- Source : public/images/portrait.JPG, convertie en WebP (portrait-508.webp et
  portrait-1016.webp pour les écrans haute densité), avec un texte alternatif.
- Largeur proportionnelle à l'écran, même proportion que dans Figma à 1512 px :
  400 / 1512 = 26.455vw.
- Minimum : sa taille à 1280 px (338.62 px). Maximum : sa taille à 1920 px
  (507.94 px). La hauteur suit (proportions conservées).
  CSS : width: clamp(338.62px, 26.455vw, 507.94px); aspect-ratio: 4 / 3;

## Interactions

### Effet « text roll » (nav-link et texte du bouton CTA)
Au survol, le texte sort par le haut et une copie identique entre par le bas.
- Lettre par lettre, en décalé : 20 ms par lettre
- Translation verticale de 100 % + légère rotation 3D sur l'axe X
- Durée : 400 ms par lettre, courbe cubic-bezier(0.76, 0, 0.24, 1)
- Conteneur en overflow hidden, la taille du texte ne change pas
- Au retrait de la souris : l'effet se joue à l'envers
- Accessibilité : texte lisible par les lecteurs d'écran (une seule fois),
  aucun effet si prefers-reduced-motion est activé

### Bouton CTA (nav-cta)
- Texte : effet text roll
- Fond au survol : accent → accent-hover (#A13333), transition 300 ms
- Destination : aucune pour l'instant (volontaire)

## Contenu dynamique
- « Paris, UTC+1 - 16:54 » : heure de Paris en direct (fuseau Europe/Paris),
  mise à jour automatiquement à chaque changement de minute, sans recharger
  la page. Le décalage suit l'heure d'été (UTC+1 l'hiver, UTC+2 l'été).
- E-mail : simple texte, non cliquable (pas de lien mailto).

## Méthode de travail
Construire dans cet ordre, et valider chaque étape avant la suivante :
1. Fondations (variables CSS, polices, classes de styles de texte)
2. Composant TextRoll
3. Composant Button
4. Composant NavLink
5. Composant Header
6. Section Hero
Vérifier le rendu à 1512 px, puis à 1280 et 1920 px.