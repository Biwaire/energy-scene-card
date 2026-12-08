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
| `batteries` | Liste `{name, power_entity, soc_entity, capacity, min_soc, max_soc}` : une tuile par batterie. À la place de `power_entity`, deux capteurs positifs : `charge_entity` et `discharge_entity` (comme Zendure). En plus : `temperature_entity` (affichée sur la tuile), `invert: true` (inverse cette batterie seule). `capacity` (kWh) donne l'heure de fin de charge / décharge, `min_soc` (%) affiche le repère de réserve et « réserve atteinte », `max_soc` (%, défaut 100) le niveau de fin de charge |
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
| `background` | URL d'une image de fond (sinon image de démo) |
| `fullscreen` | La scène remplit la vue |
| `fullscreen_button` | Bouton plein écran (défaut `true`) |
| `landscape_fullscreen` | Plein écran automatique en paysage sur téléphone |
| `points` | Positions des flux sur l'image, en % : `solar`, `house`, `grid`, `battery` (`[x, y]`) |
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

## Utiliser sa propre image

Mets ton image dans `/config/www/` puis :

```yaml
background: /local/ma-maison.jpg
```

## Dépannage

- **La carte n'apparaît pas** : vérifie que la ressource est bien chargée (F12 → console) et vide le cache.
- **Les flux vont dans le mauvais sens** : essaie `grid_invert` et `battery_invert`.
- **L'éditeur visuel ne reconnaît pas mes listes** : elles se règlent dans l'éditeur ; les réglages avancés restent en YAML.

## Nouveautés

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
