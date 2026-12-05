# 🔊 Giga Bruitages gratuits — sons, images et musiques

Collection de **bruitages gratuits** (effets sonores WAV : bruits domestiques, océan,
ambiances de Suisse…), avec des images animées sur le thème de la musique et quelques
musiques MP3. Le tout est présenté par un petit site web statique en français, sur le thème
« Atelier de réparation de jukebox ».

## 📁 Contenu du dossier

| Dossier / fichier    | À quoi il sert |
|----------------------|----------------|
| `index.html`         | Page d'accueil : mène aux trois rubriques ci-dessous |
| `Bruitage/`          | **Les bruitages** : 216 sons WAV en 4 collections (Bruitages domestiques vol. 1 et vol. 2, Océan, Suisse), plus la galerie *Audio_3D* (216 illustrations png/jpg) |
| `image/`             | **Galerie d'images** : 271 GIF animés (accessoires, danses, instruments, musiciens, notes de musique) |
| `musique/`           | **Lecteur de musique** : 7 morceaux MP3, ouvrable dans une fenêtre séparée depuis la barre d'outils |
| `_menu_targets.json` | Fichier de maintenance : liste des liens du menu principal, vérifiés à chaque génération |
| `README.md`, `.gitignore` | Cette documentation et les règles d'exclusion de git |

## ⬇️ Obtenir et utiliser les fichiers

- **En ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/2_Giga_Bruitages_gratuits/index.html>.
  On peut écouter chaque son dans le navigateur. Pour le récupérer : clic droit sur le lien
  ou le lecteur, puis « Enregistrer sous… ».
- **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur
  `index.html`. Tout fonctionne hors-ligne.
- Les bruitages sont des fichiers WAV. Ils s'importent directement dans un logiciel de
  montage audio ou vidéo (Audacity, Shotcut, DaVinci Resolve…), un jeu ou une présentation.

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

Le dépôt ne garde que les **fichiers texte** (HTML, Markdown, JSON) de la racine et des
sous-dossiers directs `Bruitage/`, `image/` et `musique/`.

- **Les médias ne sont pas versionnés** : l'audio (wav, mp3, flac, ogg…), les images
  (png, gif, jpg…), les vidéos, les PDF, les archives et les ebooks sont exclus par `.gitignore`.
- **Les sous-dossiers de 2e niveau et plus ne sont pas versionnés** (par exemple
  `Bruitage/Ocean/` ou `image/danses/`). Les pages de collection et leurs médias restent
  sur le disque et sur filedn.eu.
- Un clone du dépôt contient donc la structure et les pages de rubrique, mais les liens vers
  les collections et les lecteurs audio ne marchent qu'avec le dossier complet (en ligne ou
  copie locale).

---

# 🛠️ Détails techniques du site

Site web **statique**, **100 % hors-ligne**, en français, navigable directement depuis le
système de fichiers (`file://`). Aucun framework, aucune dépendance : tout le CSS et le JS
nécessaires au fonctionnement sont **inlinés** dans chaque page. Les ressources distantes
(filedn.eu) ne sont qu'un enrichissement facultatif et échouent silencieusement si absentes.

## 🚀 Ouverture locale

Double-cliquez sur **`index.html`** à la racine. Tout fonctionne sans connexion Internet.
Compatible Chrome, Firefox, Edge récents.

## 🗂️ Structure du site

```
/index.html                                  ← Accueil (hub racine)
│
├── Bruitage/index.html                      ← hub « Bruitages » (5 collections)
│   ├── Audio_3D/index.html  + page-2..5     ← 216 images (png/jpg)
│   ├── Bruitages_Domestiques_Vol_1/  + page-2,3   ← 101 sons (wav)
│   ├── Bruitages_Domestiques_Vol_2/index.html     ← 31 sons (wav)
│   ├── Ocean/index.html                            ← 23 sons (wav)
│   └── Suisse/index.html  + page-2                 ← 61 sons (wav)
│
├── image/index.html                         ← hub « Galerie Images » (5 collections)
│   ├── accessoires/index.html                      ← 18 gif
│   ├── danses/index.html                           ← 48 gif
│   ├── instruments/index.html  + page-2            ← 57 gif
│   ├── musiciens/index.html  + page-2,3            ← 104 gif
│   └── note_de_music/index.html                    ← 44 gif
│
└── musique/index.html                       ← Lecteur Musique (7 mp3) — aussi cible du pop-up
```

Pagination : tout dossier de **plus de 50 médias** est scindé en pages de 50
(`index.html`, `page-2.html`, …) avec navigation « Précédent · 1 2 3 · Suivant »
(la page courante est non-cliquable).

## ✨ Fonctionnalités

- **Trois menus centrés** sur chaque page (ordre fixe) :
  1. `nav.main-menu` — 11 entrées vers le site Pascal Delfosse (onglet séparé) ;
  2. `nav.social-menu` — Pinterest, Flickr, Tumblr, X, YouTube ;
  3. `header.toolbar` — barre d'outils (voir ci-dessous).
  Centrage **triple-verrouillé** : CSS `!important`, attribut `style=""` sur chaque menu,
  et un script JS one-shot (`setProperty(..., 'important')`) au `DOMContentLoaded`.
- **Barre d'outils** : ♫ **Musique** (ouvre `musique/index.html` dans une fenêtre séparée
  480×380, nom fixe `lecteurMusique` → l'audio continue pendant la navigation),
  **Police** (cycle 5 polices, persistance `localStorage["font-idx"]`, affiche la police courante),
  ⌂ **Accueil** (lien relatif vers la racine), **☀/☾ Clair-Sombre**
  (bascule `data-theme`, persistance `localStorage["theme"]`).
- **Visionneuse (lightbox)** sur les pages d'images : clic = plein écran, flèches ← → pour
  naviguer, **Échap** pour fermer, clic sur le fond pour fermer.
- **Lecteurs audio HTML5** natifs avec `preload="none"` (rien ne se télécharge avant lecture).
  Taille de fichier affichée partout ; **durée** calculée pour les `.wav` ; **dimensions**
  calculées pour les images.
- **Mode clair ET sombre** vérifiés en contraste (voir plus bas) ; **5 polices** au choix.
- **Thème** : « Atelier de réparation de jukebox » — rouge néon, chrome, turquoise, crème,
  noir vinyle. Chaque page varie (dégradé d'en-tête, motif de fond, forme des tuiles, densité
  de grille) — aucune page n'est le clone exact d'une autre.

## 🌐 Ressources externes (échec silencieux)

Chaque page injecte, depuis `filedn.eu`, en **bonus uniquement** :
`canonical`, `favicon` (png + ico), `style.css`, `basedusite.css` et `script.js`
(tous porteurs de `onerror="this.remove()"`).

- **`menu.js` distant est volontairement EXCLU** : il exécute
  `header.innerHTML = menuContent + header.innerHTML`, ce qui détruirait les boutons de la
  barre d'outils. Le menu principal est donc reproduit en HTML inline.
- **`script.js` distant est inclus** mais audité : il installe un `MutationObserver` non borné
  qui n'enrichit que `.social-menu` (effet « ripple », idempotent — vérifié : 5 liens → 5 ripples,
  pas de boucle). Le JS inline du site est **totalement indépendant** (délégation d'événements
  sur `document`) : si `script.js` est bloqué, la page reste pleinement fonctionnelle.
- Test exécuté : en désactivant les feuilles `filedn.eu`, le centrage, les couleurs, le thème
  et toute l'interactivité **restent intacts** (le CSS/JS inline est la seule dépendance de
  lisibilité).

## 🔗 Menu principal — table de mapping vérifiée (pré-flight)

Source canonique : `index_links.js`. Chaque URL testée par requête HTTP le **2026-06-06**.
La table est mémorisée dans `_menu_targets.json` (fichier préfixé `_`, **hors livrable**,
conservé pour comparer les cibles d'un build à l'autre et alerter si une URL passe en 404).

| Label menu       | URL retenue                                                                 | HTTP | Source            |
|------------------|------------------------------------------------------------------------------|------|-------------------|
| Accueil          | `…/index.html` (lien **local** dans le menu)                                 | 200  | racine            |
| Menu Rapide      | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html`                        | 200  | fallback racine\* |
| Aleatoire        | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html`          | 200  | index_links.js    |
| Mes Bannieres    | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html`| 200  | index_links.js    |
| Musique Pascal   | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html`       | 200  | index_links.js    |
| Menu Sociaux     | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html`            | 200  | index_links.js    |
| Mon Arts         | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html`   | 200  | index_links.js    |
| Video en ligne   | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html`         | 200  | index_links.js    |
| Clips Video      | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html`            | 200  | index_links.js    |
| Folie De Pascal  | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html`| 200 | index_links.js    |
| Illution Optique | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html` | 200  | index_links.js    |

\* *« Menu Rapide » n'a aucun équivalent réel dans le catalogue → repli documenté vers la racine.*
Dans le menu, **Accueil** pointe en relatif vers la racine **locale** (navigation interne) ; les
10 autres entrées ouvrent le site distant dans un nouvel onglet (`target="_blank" rel="noopener"`).

## ♿ Contraste (WCAG AA — vérifié par calcul de luminance)

Toutes les paires texte/fond principales dépassent **4.5:1** (thème sombre **et** clair) :

| Paire (thème)            | Ratio   |
|--------------------------|---------|
| Sombre — texte/fond      | 16,4:1  |
| Sombre — lien de menu    | 12,1:1  |
| Sombre — lien actif      | 5,0:1   |
| Clair — texte/fond       | 14,0:1  |
| Clair — lien de menu     | 9,1:1   |
| Légende (gris) sombre/clair | 9,2:1 / 9,3:1 |

Couleurs de menu verrouillées en `!important` pour qu'aucune feuille externe ne puisse créer
de texte invisible (cas historique « blanc sur blanc »).

## 📊 Récapitulatif chiffré

- **Médias indexés** : **710**
  - Images : **487** = 271 gif (image/) + 212 png + 4 jpg (Bruitage/Audio_3D)
  - Sons : **223** = 216 wav (Vol1 101 + Vol2 31 + Ocean 23 + Suisse 61) + 7 mp3 (musique/)
- **Pages HTML produites** : **24**
- **Collections** : **11** (5 sous Bruitage, 5 sous image, 1 musique)
- **Curseurs** (`.cur`/`.ani`) : aucun dans cette arborescence → section §9.3 sans objet.

## 🛠️ Notes de maintenance

- Le **générateur** (`_generate.py`) et le **contrôleur de tests** (`_check.py`) ont été
  retirés du livrable final conformément au cahier des charges (§12). La sortie est **idempotente**
  (deux générations successives produisent des fichiers **strictement identiques** — vérifié).
- `_menu_targets.json` (préfixé `_`) est conservé hors livrable comme mémoire de mapping
  inter-build : au prochain build, comparer ce fichier aux URL réelles et alerter en cas de 404.
