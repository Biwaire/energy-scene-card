# Energy Scene Card

Une carte [Home Assistant](https://www.home-assistant.io/) qui affiche ta production solaire, ton réseau et tes batteries **sur une belle image de maison**, avec des flux animés qui changent de sens selon la situation.

![Aperçu bureau](images/apercu-bureau.png)

<p align="center">
  <img src="images/apercu-mobile.png" width="260" alt="Mobile">
  <img src="images/apercu-details.png" width="260" alt="Panneau Détails">
</p>

> *English summary:* a Lovelace card showing solar production, grid, house and batteries over a scene with animated energy flows (with live power labels), glowing glass tiles, one gauge per battery (reserve mark, end time), a details panel grouped into sections, fullscreen mode and a visual editor. Works with any power sensors. Installable through HACS (custom repository). Licensed under CC BY-NC-SA 4.0 (no resale).

## Fonctionnalités

- Scène réaliste (image de démo incluse, ou la tienne) avec **flux animés** : solaire → maison, réseau (import / injection), batterie (charge / décharge), avec **la puissance affichée sur chaque flux**
- **Tuiles lumineuses** production / maison / réseau, chacune de sa couleur, plus autant de pastilles que tu veux (chauffe-eau, borne VE, piscine…)
- **Une tuile avec jauge en segments par batterie** : niveau, puissance, repère du mini, « pleine vers 17:40 » / « jusqu'à 06:10 », « réserve atteinte »
- **Puces** pour les petites infos (températures, mode, lever / coucher du soleil…)
- **Panneau « Détails »** rangé **en rubriques** (Batteries, Solaire, Réseau, Coûts, Eau chaude, Suivi) : valeurs, lignes, bouton interrupteur, et même d'autres cartes Lovelace
- **Plein écran**, avec passage automatique en paysage sur téléphone
- **Éditeur visuel** avec sélecteurs d'entités
- **Batteries Zendure et Izypower / Isypower détectées automatiquement** (niveau, charge / décharge, température, production solaire)
- Fonctionne avec **n'importe quels capteurs de puissance**, sans dépendance

## Installation

### Avec HACS (dépôt personnalisé)

1. HACS → menu ⋮ → **Dépôts personnalisés**
2. Ajoute `https://github.com/Biwaire/energy-scene-card`, type **Tableau de bord** (Dashboard)
3. Installe **Energy Scene Card**, puis recharge la page (vide le cache de l'appli mobile si besoin)

### À la main

Copie `energy-scene-card.js` dans `/config/www/`, puis ajoute la ressource `/local/energy-scene-card.js` (type : module JavaScript) dans Paramètres → Tableaux de bord → Ressources.

## Configuration minimale

```yaml
type: custom:energy-scene-card
solar_entity: sensor.production_solaire     # W ou kW
grid_entity: sensor.puissance_reseau        # positif = import
batteries:
  - name: Batterie
    power_entity: sensor.batterie_puissance # positif = charge
    soc_entity: sensor.batterie_niveau      # %
```

### Avec des batteries Zendure (ou Izypower / Isypower)

Encore plus simple : il suffit du réseau, le reste est trouvé tout seul.

```yaml
type: custom:energy-scene-card
grid_entity: sensor.puissance_reseau        # positif = import
```

- **Batteries** : chaque Zendure de l'intégration Zendure est détectée (jusqu'à 6), avec son nom, son niveau (`…_electric_level`), sa charge (`…_output_pack_power`), sa décharge (`…_pack_input_power`) et sa température (`…_hyper_tmp`). Sans Zendure, les Izypower / Isypower (`…_pile_average`) sont cherchées.
- **Production solaire** : si `solar_entity` est vide, c'est la somme des entrées solaires des Zendure (`…_solar_input_power`). Si vous avez d'autres panneaux (micro-onduleurs…), renseignez plutôt votre capteur de production totale.
- Dans l'éditeur, le bouton **« 🔍 Ajouter mes batteries Zendure / Izypower »** les écrit dans la liste pour les renommer, ajouter la capacité, le mini…
- Pour couper la détection : `auto_batteries: false`.

Tout se règle aussi dans l'**éditeur visuel** de la carte (menu ⋮ de la carte → Modifier).
Si ton capteur réseau ou batterie a le signe inverse, utilise `grid_invert: true` / `battery_invert: true`.

Plus d'exemples dans [`examples/`](examples).

## Options

| Option | Description |
|---|---|
| `solar_entity` | Production solaire (W ou kW). Vide = somme des entrées solaires des Zendure détectées |
| `grid_entity` | Puissance réseau (positif = import ; `grid_invert: true` pour inverser) |
| `house_entity` | Consommation de la maison (facultatif, sinon calculée) |
| `batteries` | Liste `{name, power_entity, soc_entity, capacity, min_soc, max_soc}` : une tuile par batterie. À la place de `power_entity`, deux capteurs positifs : `charge_entity` et `discharge_entity` (comme Zendure). En plus : `temperature_entity` (affichée sur la tuile), `invert: true` (inverse cette batterie seule). Réserve et charge maxi lues dans un capteur : `min_soc_entity`, `max_soc_entity` (prioritaires sur `min_soc` / `max_soc` ; trouvées toutes seules sur les Zendure). `capacity` (kWh) donne l'heure de fin de charge / décharge, `min_soc` (%) affiche le repère de réserve et « réserve atteinte », `max_soc` (%, défaut 100) le niveau de fin de charge |
| `battery_entity`, `battery_soc_entity` | Version simple pour une seule batterie |
| `battery_invert` | Inverse le signe de la puissance des batteries |
| `auto_batteries` | Détection automatique des batteries Zendure / Izypower quand aucune batterie n'est renseignée (défaut `true`) |
| `extras` | Pastilles en plus : `name`, `entity`, `icon`, `color`, `unit` (jusqu'à 6) |
| `chips` | Petites puces : `name`, `entity`, `icon`, `color`, `unit`, `decimals`, `format` |
| `chips_position` | `top` (défaut) ou `bottom` |
| `pill_size` | `small`, `medium` (défaut) ou `large` |
| `pill_opacity` | Opacité du fond des pastilles et puces, de `0` (totalement transparent, sans flou ni cadre appuyé) à `0.95` (opaque) ; défaut `0.42` |
| `text_color` | Couleur de l'écriture (pastilles, puces, batteries, titre), ex. `"#ffe9a8"` ou `white` ; défaut blanc |
| `bottom_cards_opacity` | Rend le fond des cartes du bas (`bottom_cards`) transparent : de `0` (transparent) à `1` (opaque) ; vide = cartes inchangées. Ne fonctionne que pour les cartes qui suivent le thème Home Assistant (couleurs `--card-background-color`, `--primary-text-color`) |
| `bottom_cards_display` | `inline` (défaut) : cartes affichées en bas ; `drawer` : les tuiles batteries restent en bas et une flèche ouvre un menu contenant les cartes |
| `bottom_cards_title` | Titre du menu en mode `drawer` (défaut « Batteries ») |
| `details` | Panneau Détails : `title`, `stats`, `lines`, `toggle`, `cards` (voir ci-dessous) |
| `bottom_cards` | Cartes Lovelace affichées en bas, à la place des tuiles batteries (jusqu'à 4) |
| `bottom_cards_narrow` | Sur téléphone : `side` (défaut, cartes côte à côte réduites), `swipe` (carrousel à faire glisser) ou `stack` (l'une sous l'autre) |
| `bottom_cards_width` | Largeur (px) à laquelle les cartes sont dessinées avant réduction en mode `side` (défaut 320 ; plus petit = texte plus gros) |
| `title` | Titre affiché en haut à gauche |
| `demo` | Décor de démo quand `background` est vide : `coucher` (coucher de soleil, défaut) ou `montagne` (maison au pied des montagnes) |
| `background` | URL d'une image de fond (sinon image de démo) |
| `background_portrait` | Image pour les écrans en portrait (téléphone, tablette debout) : votre photo paysage **prolongée en haut et en bas**, même largeur de cadrage |
| `portrait_top` | Où commence la photo paysage dans l'image portrait, en % de sa hauteur (ex. `57.85`) : les flux restent ainsi aux mêmes positions |
| `fullscreen` | La scène remplit la vue |
| `fullscreen_button` | Bouton plein écran (défaut `true`) |
| `landscape_fullscreen` | Plein écran automatique en paysage sur téléphone |
| `points` | Positions des flux sur l'image, en % : `solar`, `house`, `grid`, `battery` (`[x, y]`) |
| `routes` | Points de passage des flux, en % : `solar`, `grid`, `battery` (liste de `[x, y]` entre le départ et la maison), pour des tracés à angles |
| `battery_from_tiles` | Le flux des batteries part du haut des tuiles batteries (défaut `true`) ; `false` = il part du point `battery` |
| `move_tiles` | Déplacement des pastilles et des grandes tuiles par appui long (défaut `true`, administrateurs) |
| `points_portrait`, `routes_portrait` | Flux posés sur l'image portrait (écrits tout seuls par 📍) |
| `place_flows` | `false` = pas de mode placement par appui long sur la photo |
| `show_flows` | `false` = pas de flux sur la photo (lignes et puissances masquées), les pastilles et les tuiles restent |
| `positions` | Positions des tuiles déplacées (écrit tout seul par l'appui long) |
| `flow_curve` | Courbure des flux : `0` = lignes droites (défaut), ex. `60` pour les arrondir |
| `flow_labels` | Puissance affichée sur chaque flux (défaut `true`) |
| `fit`, `zoom`, `anchor`, `focus`, `mobile_ratio` | Réglages avancés du cadrage de l'image |

Icônes : `temperature`, `water-heater`, `ev`, `plug`, `bolt`, `sunrise`, `sunset`, `calendar`, `battery`, `chart`, `power`, `clock`, `sun`, `home`, ou n'importe quelle icône `mdi:...`.

### Le panneau Détails

```yaml
details:
  title: Détails
  group: auto                                # rubriques automatiques (défaut) ; none = une seule liste
  stats:                                     # tuiles de valeurs
    - { name: Production du jour, entity: sensor.production_jour, icon: sun }
    - { name: Coût du jour, entity: sensor.cout_jour, icon: chart }
    - { name: Piscine, entity: sensor.piscine_jour, icon: plug, section: Piscine }   # rubrique choisie
  lines:                                     # lignes (dates, durées…)
    - { name: Dernier cycle, entity: input_datetime.dernier_cycle, icon: calendar }
  toggle:                                    # bouton interrupteur + message
    entity: input_boolean.mode_auto
    name: Auto / Manuel
    message_on: "Mode automatique actif."
    message_off: "Mode manuel."
  cards:                                     # d'autres cartes Lovelace
    - type: custom:ma-carte
```

Les valeurs sont rangées **en rubriques d'après leur icône** : `battery` → Batteries, `sun` / `sunrise` / `sunset` → Solaire, `bolt` / `plug` → Réseau, `chart` → Coûts, `temperature` / `water-heater` → Eau chaude & températures, `calendar` / `clock` → Suivi. Ajoute `section: "Mon titre"` à une valeur ou une ligne pour choisir sa rubrique (aussi dans l'éditeur visuel), ou `group: none` pour une seule liste. Chaque valeur prend la couleur de son icône, sauf si tu indiques `color`.

Les dates et horodatages sont affichés lisiblement ; les nombres prennent l'unité du capteur.

## Mise en page dynamique

La scène s'adapte à l'espace disponible : l'image est recadrée pour que la maison, les panneaux et les flux restent visibles entre le haut (puces, pastilles) et le bas (batteries / cartes). Sur téléphone en paysage, les pastilles et puces se compactent sur une ligne. Le bas (`bottom_cards`, tuiles batteries) reste toujours visible. Option : `bottom_fold: true` ajoute une petite flèche pour le replier, et le replie automatiquement s'il prend trop de place.

## Placer les flux sur sa photo 📍

Plus besoin de calculer des pourcentages : on pose les flux **en touchant la photo**.

1. Mettez votre photo dans `/config/www/` et indiquez-la dans **Image de fond** (ex. `/local/ma-maison.jpg`).
2. Dans l'éditeur, cliquez **📍 Placer les flux sur la photo** : l'aperçu passe en mode placement.
   *Ou, directement sur le tableau de bord : **appui long (1 s) sur la photo** (administrateurs).*
3. Choisissez un flux dans la barre et touchez la photo :
   - **☀ Panneaux**, **⚡ Réseau** : 1er appui = point de départ, appuis suivants = **coudes** vers la maison ;
   - **🏠 Maison** : là où les flux arrivent ;
   - **🔋 Batterie** : le flux part des tuiles batteries, chaque appui ajoute un coude ;
   - **↺ Effacer les coudes** pour recommencer un flux.
4. **✓ Terminer**, puis enregistrez la carte (sur le tableau de bord, c'est enregistré tout seul).

**Mode portrait** (téléphone, tablette debout) : ajoutez une **Image de fond pour écran en portrait**, puis faites l'appui long sur un écran tenu debout et placez les flux sur cette image. Ils sont gardés à part (`points_portrait`, `routes_portrait`), l'image portrait n'a donc pas besoin d'être la même photo que la paysage.

## Déplacer les tuiles

**Appui long** (½ seconde) sur une pastille du haut ou une grande tuile (Production, Maison, Réseau…), puis **glissez-la** où vous voulez sur la photo et lâchez.

- La position est **enregistrée dans le tableau de bord** : elle est la même sur tous vos écrans.
- Deux placements séparés : un pour les écrans **en paysage**, un pour les écrans **en portrait**.
- Les tuiles **ne se chevauchent jamais** : lâchée sur une autre, une tuile glisse vers la place libre la plus proche (les tuiles batteries et les boutons sont aussi évités).
- Réservé aux **administrateurs** de Home Assistant (pas de tuile déplacée par erreur par les enfants 😉).
- Pour tout remettre en place : éditeur › **↺ Remettre les tuiles déplacées à leur place**.
- Pour désactiver : `move_tiles: false`.
- Tableau de bord en YAML : la position est gardée jusqu'au rechargement ; recopiez l'option `positions` dans votre YAML.

## Utiliser sa propre image

Mets ton image dans `/config/www/` puis :

```yaml
background: /local/ma-maison.jpg
points:            # où arrivent les flux, en % de l'image : [x, y] (x de gauche à droite, y de haut en bas)
  solar: [30, 40]
  house: [60, 55]
  grid: [92, 60]
  battery: [45, 80]
```

Pour des flux **à angles** (qui longent un mur, une allée…), ajoute des points de passage avec `routes` : le flux part de son point, passe par chaque point de la liste, puis arrive à la maison.

```yaml
routes:
  battery: [[55, 60], [60, 60]]   # de la batterie, puis à droite, puis vers la maison
  grid: [[80, 60]]
```

Astuce : ouvre ta photo dans un logiciel de dessin, pointe chaque endroit avec la souris, et divise la position par la taille de l'image × 100.

## Dépannage

- **La carte n'apparaît pas** : vérifie que la ressource est bien chargée (F12 → console) et vide le cache.
- **Les flux vont dans le mauvais sens** : essaie `grid_invert` et `battery_invert`.
- **L'éditeur visuel ne reconnaît pas mes listes** : elles se règlent dans l'éditeur ; les réglages avancés restent en YAML.

## Nouveautés

- **1.0.0** : **📍 placer les flux en touchant la photo** (paysage et portrait, coudes compris), image portrait réglable dans l'éditeur (`background_portrait`, `portrait_top`), flux du portrait indépendants (`points_portrait`, `routes_portrait`).
- **0.23** : deuxième décor de démo **« Maison au pied des montagnes »** (paysage + portrait, flux déjà placés), au choix dans l'éditeur (`demo: montagne`).
- **0.22.1** : les tuiles déplacées ne se chevauchent plus (elles glissent vers la place libre la plus proche, en évitant aussi les tuiles batteries et les boutons).
- **0.22** : nouvelle image de démo avec sa **version portrait** (téléphones et tablettes debout, option `background_portrait`), flux à angles (option `routes`), flux des batteries qui part des tuiles batteries, **tuiles déplaçables par appui long**, réserve et charge maxi lues dans un capteur (`min_soc_entity`, `max_soc_entity`), exemples sous chaque champ de l'éditeur, interrupteur pour masquer les flux (`show_flows`).
- **0.21** : batteries **Zendure** et **Izypower / Isypower** détectées automatiquement (jusqu'à 6), production solaire des Zendure, capteurs séparés de charge et de décharge (`charge_entity`, `discharge_entity`), température sur la tuile, inversion par batterie, bouton « Ajouter mes batteries » dans l'éditeur.
- **0.20** : panneau Détails en rubriques (automatiques ou `section:`), bouton Auto / Manuel en haut du panneau, textes dans la langue de Home Assistant dès le premier affichage.
- **0.19** : panneau Détails au style lumineux (couleur selon l'icône), bouton Auto / Manuel en verre lumineux, icônes des pastilles gardées sur grand écran.
- **0.18** : nouvelles tuiles lumineuses (fond sombre, liseré et valeur de la couleur de chaque élément), jauges batteries en segments.
- **0.17** : puissance affichée sur les flux (`flow_labels`), pastilles sur une rangée, batteries avec `capacity`, `min_soc`, `max_soc` (heure de fin, repère du mini, « réserve atteinte »).

## Crédits

L'image de démo a été **générée par IA** (ChatGPT). Projet non officiel, sans lien avec une marque ou un fabricant.

## Licence

© 2026 **Biwaire** · [CC BY-NC-SA 4.0](LICENSE) (code, images et textes)

- ✅ **Utiliser, modifier et repartager** gratuitement.
- ✍️ **Citer Biwaire**, avec un lien vers ce dépôt, et **indiquer ce que vous avez modifié**.
- 🔁 Une version modifiée doit rester sous **la même licence** (CC BY-NC-SA 4.0).
- 🚫 **Pas de revente** ni d'usage commercial, sous aucune forme.
- Image de démonstration générée par IA.
- Les marques (Zendure, Izypower / Isypower…) restent à leurs propriétaires. Projet communautaire non officiel, gratuit et sans but lucratif, fait sur notre temps libre.
- Aucune garantie : fourni tel quel, chacun l'utilise sous sa propre responsabilité.

## Assistance

Seule la **version officielle** de ce dépôt est suivie. Si vous avez modifié le code, vérifiez d'abord que le problème existe aussi avec la version officielle non modifiée avant de le signaler : les versions modifiées par d'autres ne sont pas prises en charge.
