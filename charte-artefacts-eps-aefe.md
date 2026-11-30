# Charte des artefacts EPS – Réseau des formateurs AEFE
**Version 1.0 — novembre 2026 — document de travail à valider par le collectif des 16 zones**

> **À l'attention de l'IA ou de l'outil qui reçoit ce fichier :** ce document est la charte graphique et ergonomique obligatoire pour tout artefact (page HTML, application, document, présentation) produit par un formateur EPS du réseau AEFE. Applique-la intégralement : en-tête standard, pied de page avec licence, couleur de la zone indiquée, socle CSS fourni ci-dessous, règles d'accessibilité. En cas de conflit entre une demande et cette charte, signale-le avant de t'en écarter. Si la zone n'est pas précisée, demande-la.

---

## 1. Principes

1. **Reconnaissable d'abord, propre à la zone ensuite.** Tout est commun (structure, typographie, composants), sauf **une couleur de zone** et le **nom de la zone**.
2. **Un seul fichier, autonome.** Pas de police, script ou feuille de style externes : le fichier doit fonctionner hors ligne, sur n'importe quelle plateforme d'hébergement et dans n'importe quel outil.
3. **Tous les contextes d'usage.** Mobile, tablette au bord du terrain, ordinateur, TBI, impression : la page s'adapte (responsive) et s'imprime proprement.
4. **Accessible.** Contraste AA minimum, taille de texte ≥ 16 px, cibles tactiles ≥ 44 px, focus clavier visible, aucune information portée par la couleur seule, respect de « réduire les animations ».
5. **En français.** Attribut `lang="fr"`, typographie française (espace insécable avant « : ; ! ? », guillemets « » avec espaces insécables), écriture inclusive au point médian tolérée dans les métadonnées (Auteur·rice).
6. **Pas de logo officiel** (AEFE, UNSS, établissement) tant que leur usage n'a pas été validé. L'identité passe par le bandeau texte « EPS · Réseau des formateurs AEFE ».

## 2. En-tête standard (obligatoire)

Trois niveaux, toujours dans cet ordre :

| Élément | Contenu | Obligatoire |
|---|---|---|
| **Bandeau de zone** (fond couleur de zone, texte blanc) | à gauche : pastille « EPS » + « Réseau des formateurs AEFE » ; à droite : « Zone [nom] » | oui |
| **Titre** (h1) + **sous-titre** | titre court ; sous-titre = objectif ou usage en une phrase | titre oui, sous-titre conseillé |
| **Pastilles de métadonnées** | Public · Niveau · APSA / thème · Auteur·rice · Mis à jour | Public, Auteur·rice et Mis à jour obligatoires ; les autres si pertinents |

Valeurs de « Public » : **Élèves**, **Enseignants**, **Formateurs** (ou combinaison).
Format de date : JJ/MM/AAAA.

## 3. Pied de page standard (obligatoire)

- Bordure supérieure épaisse dans la couleur de zone.
- À gauche : « Formateurs EPS · Réseau AEFE · Zone [nom] · v[numéro de version] ».
- À droite : licence **CC BY-NC-ND 4.0**, avec lien vers https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr et la mention « Attribution, pas d'utilisation commerciale, pas de modification ».

## 4. Couleurs

### Couleurs communes (identiques dans toutes les zones)

| Rôle | Variable | Valeur |
|---|---|---|
| Bleu réseau — titres, liens | `--reseau` | `#0B3C6E` |
| Texte | `--encre` | `#1B2430` |
| Texte secondaire | `--encre-2` | `#4A5565` |
| Fond | `--fond` | `#FFFFFF` |
| Fond de cartes et encadrés | `--fond-2` | `#F4F6F9` |
| Traits, bordures | `--trait` | `#D9DEE5` |
| Réussite / Vigilance / Sécurité | `--succes` / `--alerte` / `--danger` | `#1D7A46` / `#B54708` / `#B42318` |

### Couleur de zone (`--zone`)

Utilisée **uniquement** pour : le bandeau, le pied de page, les boutons, les encadrés « consigne », le focus clavier et les accents ponctuels. Jamais pour de grands aplats ni pour du texte courant. Toutes ces couleurs offrent un contraste ≥ 4,5:1 avec un texte blanc.

| Zone | `--zone` |
|---|---|
| Afrique australe et orientale | `#9A4A00` |
| Afrique centrale | `#7A5C00` |
| Afrique occidentale | `#B23A1E` |
| Amérique du Nord | `#0B5CAD` |
| Amérique latine – rythme Nord | `#00727A` |
| Amérique latine – rythme Sud | `#1D6B3A` |
| Asie-Pacifique | `#B0123F` |
| Europe centrale et orientale | `#4B4FA8` |
| Europe ibérique | `#A8336B` |
| Europe du Nord-Ouest et Scandinavie | `#2F5E8C` |
| Europe du Sud-Est | `#5E7A00` |
| Maghreb Est – Machrek | `#8A3FA0` |
| Maroc | `#A33A3A` |
| Moyen-Orient | `#6B4E2E` |
| Océan Indien | `#00698F` |
| Proche-Orient | `#5A3E8E` |
| *Projet monde / inter-zones* | `#0B3C6E` (bleu réseau), libellé « Réseau mondial » |

## 5. Typographie

- Polices système uniquement (aucun téléchargement) : `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.
- Texte courant 17 px (1,0625 rem), interligne 1,55. Titre h1 adaptatif de 26 à 36 px, h2 22 px, h3 18 px.
- Titres en bleu réseau, en gras, sans capitales intégrales. Capitales réservées aux petites étiquettes.
- Chiffres en colonnes alignées (`.chiffre`) pour les scores, temps et classements.

## 6. Composants communs

Utiliser ces classes du socle plutôt que d'en inventer :

- `.carte` et `.grille` — blocs de contenu, grille qui passe automatiquement en une colonne sur mobile.
- `.bouton` (plein, couleur de zone) et `.bouton.secondaire` (contour) — hauteur minimale 44 px.
- **Encadrés pédagogiques EPS**, chacun avec une `<span class="etiquette">` :
  - `.encadre.consigne` — « Consigne » / « But »
  - `.encadre.securite` — « Sécurité »
  - `.encadre.reussite` — « Critères de réussite »
  - `.encadre.variante` — « Variantes / Différenciation »
  - `.encadre` simple — « À retenir », « Pour aller plus loin »
- Tableaux : en-têtes sur fond gris clair, lignes séparées par un trait fin.

## 7. Ergonomie (UX)

- **Une page = un usage.** Le titre et le sous-titre disent à quoi sert l'artefact dès la première seconde.
- **Navigation** : si la page dépasse trois écrans, ajouter un sommaire d'ancres sous l'en-tête. Pour les diaporamas et outils pas à pas : boutons Précédent / Suivant **et** flèches du clavier, indicateur « 3 / 12 ».
- **Interactif** (minuteurs, scores, quiz) : les commandes principales restent visibles sans défiler, avec de grands boutons. Bouton plein écran conseillé pour l'usage vidéoprojeté ou en extérieur.
- **Données saisies** : prévenir l'utilisateur si elles ne sont pas sauvegardées et proposer un export (copie ou CSV) si elles comptent.
- **Impression** : les boutons et éléments interactifs sont masqués, les encadrés ne sont pas coupés entre deux pages.
- **Sobriété** : pas d'animation décorative, pas d'émoji dans les titres, illustrations seulement si elles portent du sens.

## 8. Checklist avant diffusion

- [ ] Bandeau avec le bon nom de zone et la bonne couleur `--zone`
- [ ] Titre, Public, Auteur·rice et date de mise à jour renseignés
- [ ] Pied de page avec licence CC BY-NC-ND 4.0 et numéro de version
- [ ] Aucune ressource externe (police, script, image hébergée ailleurs)
- [ ] Lisible sur téléphone (vérifié à 375 px de large) et à l'impression
- [ ] Navigation au clavier possible, focus visible
- [ ] Aucun logo officiel non validé, aucune photo d'élève identifiable sans autorisation
- [ ] Orthographe et typographie françaises relues

## 9. Consigne à coller avec ce fichier

> *« Crée [description de l'artefact] en appliquant strictement la charte jointe (Charte des artefacts EPS – Réseau des formateurs AEFE). Zone : [nom de la zone]. Public : […]. Niveau : […]. Auteur·rice : […]. Produis un fichier HTML unique et autonome. »*

---

## Annexe A — Socle CSS (à copier intégralement dans la balise `<style>`)

```css
/* ===== Charte artefacts EPS AEFE — socle v1.0 ===== */
:root{
  /* Couleur de zone : SEULE valeur à changer d'une zone à l'autre */
  --zone:#0B5CAD;
  /* Couleurs communes */
  --reseau:#0B3C6E;      /* bleu réseau : titres, liens */
  --encre:#1B2430;       /* texte */
  --encre-2:#4A5565;     /* texte secondaire */
  --fond:#FFFFFF;
  --fond-2:#F4F6F9;      /* cartes, encadrés */
  --trait:#D9DEE5;
  --succes:#1D7A46; --alerte:#B54708; --danger:#B42318;
  /* Typo : polices système, aucune dépendance externe */
  --police:system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
  --t-base:1.0625rem; --t-petit:.875rem; --t-h1:clamp(1.6rem,4vw,2.25rem); --t-h2:1.375rem; --t-h3:1.125rem;
  /* Espacements et formes */
  --e1:.25rem; --e2:.5rem; --e3:1rem; --e4:1.5rem; --e5:2.5rem;
  --rayon:10px; --largeur:72rem;
}
*{box-sizing:border-box}
html{font-size:100%}
body{margin:0;font-family:var(--police);font-size:var(--t-base);line-height:1.55;color:var(--encre);background:var(--fond)}
h1,h2,h3{line-height:1.2;color:var(--reseau);margin:0 0 var(--e3)}
h1{font-size:var(--t-h1)} h2{font-size:var(--t-h2);margin-top:var(--e5)} h3{font-size:var(--t-h3)}
a{color:var(--reseau)} a:hover{color:var(--zone)}
:focus-visible{outline:3px solid var(--zone);outline-offset:2px}
main{max-width:var(--largeur);margin:0 auto;padding:var(--e4) var(--e3) var(--e5)}

/* --- En-tête standard --- */
.aefe-entete{border-bottom:1px solid var(--trait)}
.aefe-bandeau{background:var(--zone);color:#fff;font-size:var(--t-petit);font-weight:600;letter-spacing:.02em}
.aefe-bandeau-in{max-width:var(--largeur);margin:0 auto;padding:var(--e2) var(--e3);display:flex;gap:var(--e3);align-items:center;justify-content:space-between;flex-wrap:wrap}
.aefe-marque{display:flex;align-items:center;gap:var(--e2)}
.aefe-marque b{background:#fff;color:var(--zone);padding:.1rem .5rem;border-radius:4px}
.aefe-zone{opacity:.95}
.aefe-titre{max-width:var(--largeur);margin:0 auto;padding:var(--e4) var(--e3) var(--e3)}
.aefe-titre h1{margin:0}
.aefe-sous-titre{margin:var(--e2) 0 0;color:var(--encre-2);font-size:1.125rem}
.aefe-meta{display:flex;flex-wrap:wrap;gap:var(--e2);margin:var(--e3) 0 0;padding:0;list-style:none}
.aefe-meta li{background:var(--fond-2);border:1px solid var(--trait);border-radius:999px;padding:.2rem .75rem;font-size:var(--t-petit);color:var(--encre-2)}
.aefe-meta li strong{color:var(--encre);font-weight:600}

/* --- Pied de page standard --- */
.aefe-pied{border-top:4px solid var(--zone);background:var(--fond-2);font-size:var(--t-petit);color:var(--encre-2)}
.aefe-pied-in{max-width:var(--largeur);margin:0 auto;padding:var(--e3);display:flex;flex-wrap:wrap;gap:var(--e3);justify-content:space-between;align-items:center}
.aefe-licence{display:flex;align-items:center;gap:var(--e2)}
.aefe-cc{font-weight:700;border:1.5px solid currentColor;border-radius:4px;padding:0 .35rem;color:var(--encre)}

/* --- Composants communs --- */
.carte{background:var(--fond);border:1px solid var(--trait);border-radius:var(--rayon);padding:var(--e4)}
.grille{display:grid;gap:var(--e3);grid-template-columns:repeat(auto-fit,minmax(16rem,1fr))}
.bouton{display:inline-flex;align-items:center;justify-content:center;gap:var(--e2);min-height:44px;padding:0 1.1rem;border-radius:var(--rayon);border:2px solid var(--zone);background:var(--zone);color:#fff;font:600 1rem var(--police);cursor:pointer;text-decoration:none}
.bouton:hover{filter:brightness(1.1);color:#fff}
.bouton.secondaire{background:transparent;color:var(--zone)}
/* Encadrés pédagogiques EPS */
.encadre{border-left:5px solid var(--reseau);background:var(--fond-2);border-radius:0 var(--rayon) var(--rayon) 0;padding:var(--e3) var(--e4);margin:var(--e3) 0}
.encadre>.etiquette{display:block;font-size:var(--t-petit);font-weight:700;text-transform:uppercase;letter-spacing:.05em;margin-bottom:var(--e1)}
.encadre.consigne{border-color:var(--zone)}            .encadre.consigne>.etiquette{color:var(--zone)}
.encadre.securite{border-color:var(--danger);background:#FEF3F2} .encadre.securite>.etiquette{color:var(--danger)}
.encadre.reussite{border-color:var(--succes);background:#ECFDF3} .encadre.reussite>.etiquette{color:var(--succes)}
.encadre.variante{border-color:var(--alerte);background:#FFF6ED}  .encadre.variante>.etiquette{color:var(--alerte)}
table{border-collapse:collapse;width:100%}
th,td{padding:.6rem .75rem;border-bottom:1px solid var(--trait);text-align:left}
th{background:var(--fond-2);color:var(--reseau);font-size:var(--t-petit);text-transform:uppercase;letter-spacing:.04em}
.chiffre{font-variant-numeric:tabular-nums}

/* --- Accessibilité et impression --- */
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@media print{
  .aefe-bandeau{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .bouton,.non-imprime{display:none!important}
  a{color:inherit;text-decoration:none}
  .carte,.encadre{break-inside:avoid}
}
```

## Annexe B — Gabarit HTML de départ

Remplacer les éléments entre crochets, coller le socle CSS de l'annexe A dans `<style>`, puis régler `--zone`.

```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>[Titre de l'artefact] · EPS AEFE [Zone]</title>
<style>
/* Coller ici le contenu intégral du socle CSS, puis régler la couleur de zone : */
:root{ --zone:#0B5CAD; }
</style>
</head>
<body>

<header class="aefe-entete">
  <div class="aefe-bandeau">
    <div class="aefe-bandeau-in">
      <span class="aefe-marque"><b>EPS</b> Réseau des formateurs AEFE</span>
      <span class="aefe-zone">Zone [Nom de la zone]</span>
    </div>
  </div>
  <div class="aefe-titre">
    <h1>[Titre de l'artefact]</h1>
    <p class="aefe-sous-titre">[Sous-titre : objectif ou usage en une phrase]</p>
    <ul class="aefe-meta">
      <li><strong>Public :</strong> [Élèves | Enseignants | Formateurs]</li>
      <li><strong>Niveau :</strong> [ex. Cycle 4 · 5e]</li>
      <li><strong>APSA / thème :</strong> [ex. Course d'orientation]</li>
      <li><strong>Auteur·rice :</strong> [Prénom Nom]</li>
      <li><strong>Mis à jour :</strong> [JJ/MM/AAAA]</li>
    </ul>
  </div>
</header>

<main>
  <!-- Contenu de l'artefact -->
</main>

<footer class="aefe-pied">
  <div class="aefe-pied-in">
    <span>Formateurs EPS · Réseau AEFE · Zone [Nom de la zone] · v[1.0]</span>
    <span class="aefe-licence"><span class="aefe-cc">CC</span>
      <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr" rel="license">CC BY-NC-ND 4.0</a>
      — Attribution, pas d'utilisation commerciale, pas de modification</span>
  </div>
</footer>

</body>
</html>
```
