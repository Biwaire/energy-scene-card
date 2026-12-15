# Energy Scene Card

Une carte [Home Assistant](https://www.home-assistant.io/) qui affiche ta production solaire, ton réseau et tes batteries **sur une photo de maison**, avec des **flux d'énergie animés** qui changent de sens selon la situation. Elle marche en paysage comme en portrait, sur PC, tablette et téléphone.

![Aperçu : coucher de soleil](images/apercu-bureau.png)

<p align="center">
  <img src="images/apercu-montagne.png" width="520" alt="Décor Maison au pied des montagnes">
  <img src="images/apercu-mer-jour.png" width="520" alt="Décor Maison au bord de la mer, de jour">
  <img src="images/apercu-mer.png" width="520" alt="Décor Maison au bord de la mer, coucher de soleil">
  <img src="images/apercu-mer-nuit.png" width="520" alt="Décor Maison au bord de la mer, de nuit">
  <img src="images/apercu-tracker.png" width="520" alt="Décor Maison et panneaux solaires sur tracker">
</p>
<p align="center">
  <img src="images/apercu-mobile.png" width="240" alt="Portrait sur téléphone">
  <img src="images/apercu-details.png" width="240" alt="Panneau Détails">
</p>

> *English summary:* a Lovelace card showing solar, grid, house and batteries over a house photo with animated energy flows and live power labels. Two demo scenes (landscape + portrait), your own photo with **tap-to-place flows**, draggable tiles, one gauge per battery, Zendure / Izypower auto-detection, a details panel, fullscreen and a visual editor. Install through the Home Assistant Marketplace (Settings › Marketplace › Add from link, type Dashboard). Licensed CC BY-NC-SA 4.0 (no resale).

## 🚀 Démarrage rapide

1. **Installer** : Paramètres › **Marketplace** (anciennement HACS) › **Ajouter depuis un lien** › `https://github.com/Biwaire/energy-scene-card` › Installer.
2. **Afficher** : ouvre un tableau de bord › ✏️ Modifier › **+ Ajouter une carte** › cherche **Energy Scene Card**.
3. **Régler** : les batteries Zendure / Izypower sont trouvées toutes seules ; choisis au moins ton **capteur réseau**, le reste se règle dans l'éditeur visuel (chaque champ a un exemple).

Rien ne s'affiche ? Vide le cache (Ctrl + F5 sur PC, cache de l'appli sur téléphone).

## ✨ Fonctionnalités

- **Flux animés** solaire → maison, réseau (achat / revente), batteries (charge / décharge), avec **la puissance sur chaque flux**, en lignes droites, en courbes ou **à angles**.
- **Quatre images par défaut** intégrées : *Coucher de soleil*, *Maison au pied des montagnes*, *Maison au bord de la mer* et *Maison et panneaux solaires sur tracker*, chacun en **paysage et en portrait**, avec les flux déjà placés.
- **Ta propre photo**, avec les flux posés **en touchant la photo 📍**, en paysage comme en portrait.
- **Tuiles lumineuses** Production / Maison / Réseau et autant de pastilles que tu veux (chauffe-eau, borne, piscine…), **déplaçables par appui long**, sans jamais se chevaucher.
- **Une tuile-jauge par batterie** : niveau, puissance, température, repère de réserve, « pleine vers 17:40 » / « jusqu'à 06:10 », « réserve atteinte ».
- **Batteries Zendure et Izypower / Isypower détectées automatiquement** (jusqu'à 6), avec réserve et charge maxi lues dans un capteur.
- **Puces** pour les petites infos (températures, mode, lever / coucher du soleil…).
- **Panneau « Détails »** en rubriques : valeurs, lignes, interrupteur Auto / Manuel, et même d'autres cartes.
- **Panneau Maison 🏠** : **équipements** à allumer / éteindre (pompe de piscine, chauffe-eau, lumières…), **chauffage** (température actuelle, consigne − / +, modes Chauffe, Clim, Auto…), **caméras** et **compteurs** eau / gaz, dans des onglets.
- **Plein écran**, **éditeur visuel** avec exemples, textes en français ou en anglais selon Home Assistant.
- Fonctionne avec **n'importe quels capteurs de puissance**, sans dépendance.

## 📥 Installation

### Avec le Marketplace (Home Assistant 2026.11 et plus)

1. **Paramètres › Marketplace** (il a remplacé HACS)
2. **Ajouter depuis un lien** › colle `https://github.com/Biwaire/energy-scene-card`
3. Installe **Energy Scene Card**, puis recharge la page (Ctrl + F5, ou vide le cache de l'appli)

> Home Assistant 2026.10 ou plus ancien : même chose dans HACS › ⋮ › Dépôts personnalisés, type **Tableau de bord**.

### À la main

Copie `energy-scene-card.js` dans `/config/www/`, puis ajoute la ressource `/local/energy-scene-card.js` (type : module JavaScript) dans Paramètres › Tableaux de bord › Ressources.

> 💡 Tu remplaces le fichier à la main dans `/config/www/community/energy-scene-card/` ? **Supprime aussi `energy-scene-card.js.gz`**, sinon Home Assistant continue d'envoyer l'ancienne version.

## ⚙️ Configuration

### Avec des batteries Zendure (ou Izypower / Isypower)

Le plus simple : seul le réseau est nécessaire, le reste est trouvé tout seul.

```yaml
type: custom:energy-scene-card
grid_entity: sensor.puissance_reseau        # positif = achat
```

- **Batteries** : chaque Zendure est détectée (jusqu'à 6) avec son nom, son niveau (`…_electric_level`), sa charge (`…_output_pack_power`), sa décharge (`…_pack_input_power`), sa température (`…_hyper_tmp`), sa réserve (`…_min_soc`) et sa charge maxi (`…_soc_set`). Sans Zendure, les Izypower / Isypower (`…_pile_average`) sont cherchées.
- **Production solaire** : si `solar_entity` est vide, c'est la somme des entrées solaires des Zendure (`…_solar_input_power`). Si tu as d'autres panneaux (micro-onduleurs…), renseigne plutôt ton capteur de production totale.
- Le bouton **« 🔍 Ajouter mes batteries Zendure / Izypower »** de l'éditeur les écrit dans la liste, pour les renommer ou ajouter la capacité.
- Pour couper la détection : `auto_batteries: false`.

### Avec d'autres capteurs

```yaml
type: custom:energy-scene-card
solar_entity: sensor.production_solaire     # W ou kW
grid_entity: sensor.puissance_reseau        # positif = achat
batteries:
  - name: Batterie
    power_entity: sensor.batterie_puissance # positif = charge
    soc_entity: sensor.batterie_niveau      # %
    capacity: 5                             # kWh (heure de fin de charge / décharge)
    min_soc: 10                             # % (ou min_soc_entity: number.…_min_soc)
```

Capteur réseau ou batterie dans le mauvais sens ? `grid_invert: true` / `battery_invert: true` (ou `invert: true` sur une seule batterie).
Plus d'exemples dans [`examples/`](examples).

## 🏡 Décors et photo

### Les images par défaut

Quand **Image de fond** est vide, la carte utilise une de ses images par défaut, au choix dans l'éditeur (**Image par défaut**). Les valeurs affichées sont celles de tes vrais capteurs :

| Décor | YAML |
|---|---|
| Coucher de soleil (défaut) | `demo: coucher` |
| Maison au pied des montagnes | `demo: montagne` |
| Maison au bord de la mer (jour, coucher de soleil et nuit, change tout seul avec le soleil) | `demo: ocean` |
| Maison et panneaux solaires sur tracker | `demo: tracker` |

Chacun a sa version **portrait** : sur téléphone ou tablette tenus debout, la carte bascule toute seule dessus.

### Ta propre photo : placer les flux 📍

Plus besoin de calculer des pourcentages : on pose les flux **en touchant la photo**.

1. Mets ta photo dans `/config/www/` et indique-la dans **Image de fond** (ex. `/local/ma-maison.jpg`).
2. Dans l'éditeur, clique **📍 Placer les flux sur la photo** : l'aperçu passe en mode placement.
   *Ou, directement sur le tableau de bord : **appui long (1 s) sur la photo** (administrateurs).*
3. Choisis un flux dans la barre, puis touche la photo :
   - **☀ Panneaux**, **⚡ Réseau** : 1er appui = point de départ, appuis suivants = **coudes** vers la maison ;
   - **🏠 Maison** : là où les flux arrivent ;
   - **🔋 Batterie** : le flux part des tuiles batteries, chaque appui ajoute un coude ;
   - **↺ Effacer les coudes** pour recommencer un flux.
4. **✓ Terminer**, puis enregistre la carte (sur le tableau de bord, c'est enregistré tout seul).

### Mode portrait avec ta photo

Ajoute une **Image de fond pour écran en portrait** (`background_portrait`), puis, sur un écran tenu debout, fais un **appui long** sur la photo et place les flux sur cette image. Ils sont gardés à part (`points_portrait`, `routes_portrait`) : l'image portrait n'a pas besoin d'être la même photo que la paysage.

Si ton image portrait est exactement la photo paysage **prolongée en haut et en bas**, tu peux à la place indiquer `portrait_top` (où commence la photo paysage, en % de la hauteur) : les flux du paysage sont alors repris tels quels.

### En YAML, pour les curieux

```yaml
background: /local/ma-maison.jpg
points:                            # en % de l'image : [x, y]
  solar: [30, 40]
  house: [60, 55]
  grid: [92, 60]
routes:                            # coudes entre le départ et la maison
  grid: [[80, 60]]
```

## ✋ Déplacer les tuiles

**Appui long** (½ s) sur une pastille du haut ou une grande tuile (Production, Maison, Réseau…), puis **glisse-la** où tu veux sur la photo et lâche.

- La position est **enregistrée dans le tableau de bord**, avec **un placement par appareil et par orientation** : téléphone, tablette, ordinateur × paysage, portrait. Placer tes tuiles sur le téléphone ne change rien sur la tablette.
- **Aimant** : en approchant une autre tuile, elle s'aligne toute seule (même bord, côte à côte ou l'une sous l'autre, centres alignés), avec une ligne guide bleue.
- Les tuiles **ne se chevauchent jamais** : lâchée sur une autre, une tuile glisse vers la place libre la plus proche (tuiles batteries et boutons évités aussi).
- Réservé aux **administrateurs** (pas de tuile déplacée par erreur par les enfants 😉).
- Tout remettre en place : éditeur › **↺ Remettre les tuiles déplacées à leur place**. Désactiver : `move_tiles: false`.
- Tableau de bord en YAML : la position est gardée jusqu'au rechargement ; recopie l'option `positions` dans ton YAML.

## 📋 Le panneau Détails

```yaml
details:
  title: Détails
  group: auto                                # rubriques automatiques (défaut) ; none = une seule liste
  stats:                                     # tuiles de valeurs
    - { name: Production du jour, entity: sensor.production_jour, icon: sun }
    - { name: Coût du jour, entity: sensor.cout_jour, icon: chart }
    - { name: Piscine, entity: sensor.piscine_jour, icon: plug, section: Piscine }
  lines:                                     # lignes (dates, durées…)
    - { name: Dernier cycle, entity: input_datetime.dernier_cycle, icon: calendar }
  toggle:                                    # interrupteur + message
    entity: input_boolean.mode_auto
    name: Auto / Manuel
  cards:                                     # d'autres cartes Lovelace
    - type: custom:ma-carte
```

Les valeurs sont rangées **en rubriques d'après leur icône** : `battery` → Batteries, `sun` / `sunrise` / `sunset` → Solaire, `bolt` / `plug` → Réseau, `chart` → Coûts, `temperature` / `water-heater` → Eau chaude & températures, `calendar` / `clock` → Suivi. `section: "Mon titre"` choisit la rubrique, `group: none` fait une seule liste.

## 🏠 Le panneau Maison

Un bouton maison apparaît en haut à droite dès que tu renseignes une de ces listes. Il ouvre un panneau avec des onglets :

- **Équipements** : des interrupteurs personnalisables (pompe de piscine, chauffe-eau, lumière, prise…). Un appui allume ou éteint, un appui long ouvre la fiche Home Assistant. Tu peux afficher la puissance consommée avec un capteur. Les scripts, scènes et boutons ont un simple « Lancer ».
- **Chauffage** : une fiche par thermostat (`climate.*`) avec la température actuelle, la consigne réglable par − / + (envoyée 0,7 s après le dernier appui) et les boutons de mode proposés par ton thermostat (Arrêt, Chauffe, Clim, Auto, Déshum., Ventil.). Un `switch` ou un `input_boolean` (radiateur sur prise, fil pilote…) a simplement Allumer / Éteindre.
- **Caméras** : l'image de chaque caméra, rafraîchie toutes les 10 s environ. Touche une caméra pour ouvrir le direct.
- **Compteurs** : eau, gaz, ou tout autre capteur, avec une icône et une couleur automatiques. Touche pour voir l'historique.

Tout se règle dans l'éditeur visuel (rubriques 🏠). En YAML :

```yaml
switches:
  - entity: switch.pompe_piscine
    name: Pompe piscine
    icon: mdi:pool
    power_entity: sensor.pompe_piscine_puissance   # facultatif
  - switch.chauffe_eau
  - light.terrasse
  - script.arrosage
heating:
  - climate.salon
  - entity: climate.chambre
    name: Chambre
cameras:
  - camera.jardin
meters:
  - entity: sensor.compteur_eau
    name: Eau
  - entity: sensor.compteur_gaz
    name: Gaz
    icon: mdi:fire
    color: "#ffb547"
house_panel_title: Maison   # facultatif
```

### Batteries, chauffe-eau, borne et piscine

Le panneau Maison gagne les onglets **Batteries** (mode de gestion, puissances max, seuils, planning de recharge), **Chauffe-eau**, **Borne** et **Piscine**. Une pastille `extras` dont l'entité est la puissance de la borne (ou qui a `panel: ev`, `ecs` ou `pool`) ouvre directement le bon onglet.

Quatre panneaux de commande, **tout se règle dans l'éditeur visuel** (rubrique « 🏠 Panneau Maison » ou « Batteries, chauffe-eau, borne et piscine ») : ajoute une commande, choisis l'entité, son nom, et dans « Options » l'unité, le pas, la tension (pour afficher des ampères), les boutons rapides, la confirmation… Les flèches ↑ ↓ changent l'ordre. Le YAML reste possible :

- **Batteries** (`battery_panel`) : mode de gestion, puissances max avec boutons rapides, seuils, planning de recharge, LED et off-grid.
- **Chauffe-eau** : tes scripts (forçage, arrêt, programme), avec l'état du forçage en cours, et tes interrupteurs.
- **Borne** : état de la borne, intensité réglable en ampères, marche / arrêt, mode, sources d'énergie, modes autorisés, planning et tes voitures.
- **Piscine** : pompe automatique avec sa plage horaire, marche forcée avec durée et temps restant.

Chaque commande s'affiche selon son type d'entité :

| Entité | Affichage |
|---|---|
| `script`, `scene`, `button` | bouton ▶ « Lancer » (`confirm:` demande une confirmation, `state_entity:` affiche une valeur, ex. la durée du forçage) |
| `input_boolean`, `switch`, `light`, `automation` | interrupteur (`readonly: true` = simple voyant) |
| `input_number`, `number` | − valeur + (`voltage: 230` affiche des ampères, `min` / `max` / `step` / `unit`, `presets: [0, 2400]` ajoute des boutons rapides) |
| `input_select`, `select` | un bouton par choix (`labels:` pour renommer) |
| `input_datetime` | heure modifiable |
| `timer` | temps restant |
| autre (`sensor`…) | valeur, et sa fiche au toucher |

```yaml
battery_panel:
  sections:
    - title: Mode de gestion
      controls:
        - entity: input_select.xxx_mode_batteries
    - title: Puissances maximales
      controls:
        - entity: number.xxx_max_charge_power
          name: Puissance de charge max
          step: 50
          presets: [50, 2400, 4800]
    - title: Planning de recharge
      toggle: input_boolean.xxx_planning_recharge
      controls:
        - entity: input_number.xxx_recharge_puissance
          name: Puissance planifiée
      slots:
        - name: Nuit
          start: input_datetime.xxx_debut_nuit
          end: input_datetime.xxx_fin_nuit
water_heater:
  controls:
    - entity: script.xxx_forcage_palier
      name: Forçage par palier
      state_entity: input_number.xxx_force_duree   # 0 = OFF, sinon « 30 min »
      unit: min
    - entity: script.xxx_forcage_off
      name: Arrêter le forçage
    - entity: script.xxx_programme
      name: Programme 14h34 → 17h04
      confirm: Lancer le programme ?
    - entity: input_boolean.xxx_forcage_nuit
      name: Forçage nuit
charger:
  name: Borne
  status_entity: sensor.xxx_etat_de_charge         # Débranchée, Branchée, En charge…
  power_entity: sensor.xxx_puissance               # au-dessus de 100 W : « En charge »
  info:
    - entity: sensor.xxx_energie
      name: Énergie
  sections:
    - controls:
        - entity: number.xxx_puissance_maximale_de_charge
          name: Intensité
          voltage: 230
          min: 6
          max: 32
        - entity: switch.xxx_demarrer_la_recharge
          name: Recharge
        - entity: select.xxx_mode_de_controle
          name: Mode
    - title: Modes autorisés
      controls:
        - entity: input_boolean.xxx_charge_boost
          name: Boost
    - title: Planning
      toggle: input_boolean.xxx_planning_recharge
      slots:
        - name: Nuit
          start: input_datetime.xxx_debut_nuit
          end: input_datetime.xxx_fin_nuit
  cars:
    - name: Ma voiture
      soc: sensor.xxx_batterie
      range: sensor.xxx_autonomie
      charging: binary_sensor.xxx_en_charge
      plug: sensor.xxx_etat_du_branchement
      time_left: sensor.xxx_temps_de_charge_restant
pool:
  name: Piscine
  state_entity: switch.xxx_pompe                   # facultatif
  sections:
    - title: Pompe automatique
      controls:
        - entity: input_boolean.xxx_piscine_auto
          name: Mode automatique
      slots:
        - name: Plage
          start: input_datetime.xxx_piscine_debut
          end: input_datetime.xxx_piscine_fin
    - title: Marche forcée
      controls:
        - entity: input_boolean.xxx_piscine_forcee
          name: Marche forcée
        - entity: input_number.xxx_piscine_duree
          name: Durée
        - entity: timer.xxx_piscine
          name: Temps restant
```

## ⚡ Puissance souscrite et dépassements

Dans l'éditeur, rubrique **⚡ Puissance souscrite et alerte** : règle ta puissance souscrite de 3 à 22 kW et le seuil d'alerte (90 % par défaut).

- Au-dessus du seuil d'alerte, la pastille **Réseau** passe en **orange**.
- Au-delà de la puissance souscrite, elle **clignote en rouge** : « ⚠ Dépassement · 122 % ».
- **Alerte sonore** : un triple bip au début du dépassement, puis toutes les 30 s. Pour ne jamais avoir de son, décoche « Alerte sonore » dans l'éditeur (`sound: false`).
- Toucher la pastille Réseau ouvre l'onglet **Réseau** du panneau Maison : jauge, dépassements du jour, dernier dépassement, pic le plus haut (retenus sur l'appareil), boutons « Couper le son », « Tester le son » et « Effacer l'historique ».

Même format que la Biwaire Maison Card, tu peux copier le bloc de l'une à l'autre :

```yaml
grid_info:
  limit: 9      # kW
  alert: 90     # %
  sound: true   # alerte sonore
```

## 🔧 Toutes les options

**Capteurs et batteries**

| Option | Description |
|---|---|
| `solar_entity` | Production solaire (W ou kW). Vide = entrées solaires des Zendure détectées |
| `grid_entity` | Puissance réseau (positif = achat) · `grid_invert: true` pour inverser |
| `house_entity` | Consommation de la maison (facultatif, sinon calculée) |
| `batteries` | Une tuile par batterie : `name`, `soc_entity`, `power_entity` **ou** `charge_entity` + `discharge_entity`, `temperature_entity`, `capacity` (kWh), `min_soc` / `min_soc_entity`, `max_soc` / `max_soc_entity`, `invert` |
| `battery_entity`, `battery_soc_entity` | Version simple pour une seule batterie |
| `battery_invert` | Inverse le sens de toutes les batteries |
| `auto_batteries` | Détection Zendure / Izypower quand aucune batterie n'est renseignée (défaut `true`) |

**Décor et flux**

| Option | Description |
|---|---|
| `demo` | Image par défaut : `coucher` (défaut), `montagne`, `ocean` ou `tracker` |
| `background` | Ta photo (sinon image par défaut) |
| `background_portrait` | Ta photo pour les écrans en portrait |
| `portrait_top` | Seulement si l'image portrait est la photo paysage prolongée : où elle commence (%) |
| `points`, `routes` | Flux sur la photo paysage (écrits tout seuls par 📍) |
| `points_portrait`, `routes_portrait` | Flux sur la photo portrait (écrits tout seuls par 📍) |
| `place_flows` | `false` = pas de mode placement par appui long |
| `show_flows` | `false` = photo seule, sans flux |
| `switches` | équipements du panneau Maison (`entity`, `name`, `icon`, `color`, `power_entity`) : switch, light, input_boolean, fan, script, scene, button… |
| `heating` | thermostats du panneau Maison (`climate`, `switch`, `input_boolean`) |
| `cameras` | caméras du panneau Maison |
| `meters` | compteurs du panneau Maison (`entity`, `name`, `icon`, `color`) |
| `house_panel_title` | titre du panneau Maison (défaut « Maison ») |
| `battery_from_tiles` | Le flux des batteries part des tuiles (défaut `true`) |
| `flow_curve` | `0` = lignes droites (défaut), ex. `60` pour des courbes |
| `flow_labels` | Puissance affichée sur les flux (défaut `true`) |
| `fit`, `zoom`, `anchor`, `focus`, `mobile_ratio` | Réglages avancés du cadrage |

**Tuiles, puces et affichage**

| Option | Description |
|---|---|
| `title` | Titre en haut à gauche |
| `extras` | Pastilles en plus : `name`, `entity`, `icon`, `color`, `unit` (jusqu'à 6) |
| `chips` | Petites puces : `name`, `entity`, `icon`, `color`, `unit`, `decimals`, `format` |
| `chips_position` | `top` (défaut) ou `bottom` |
| `move_tiles` | Déplacement par appui long (défaut `true`, administrateurs) · `positions` est écrit tout seul |
| `pill_size` | `small`, `medium` (défaut) ou `large` |
| `pill_opacity` | Opacité du fond des pastilles, de `0` à `0.95` (défaut `0.42`) |
| `text_color` | Couleur de l'écriture, ex. `"#ffe9a8"` |
| `bottom_cards` | Cartes Lovelace en bas, à la place des tuiles batteries (jusqu'à 4) |
| `bottom_cards_display` | `inline` (défaut) ou `drawer` (menu avec flèche) · `bottom_cards_title` |
| `bottom_cards_opacity` | Transparence du fond des cartes du bas, de `0` à `1` |
| `bottom_cards_narrow` | Sur téléphone : `side` (défaut), `swipe` ou `stack` · `bottom_cards_width` |
| `bottom_fold` | Petite flèche pour replier le bas |
| `details` | Panneau Détails (voir plus haut) |
| `fullscreen`, `fullscreen_button`, `landscape_fullscreen` | Plein écran, bouton, plein écran auto en paysage sur téléphone |

Icônes : `temperature`, `water-heater`, `ev`, `plug`, `bolt`, `sunrise`, `sunset`, `calendar`, `battery`, `chart`, `power`, `clock`, `sun`, `home`, ou n'importe quelle icône `mdi:...`.

## 🩺 Dépannage

- **La carte n'apparaît pas / l'ancienne version reste** : vide le cache (Ctrl + F5). En installation à la main, supprime le fichier `.gz`. Vérifie la version : F12 › Console › ligne orange **ENERGY-SCENE-CARD v…**.
- **Les flux vont dans le mauvais sens** : `grid_invert`, `battery_invert`, ou `invert` sur une batterie.
- **Les flux ne tombent pas au bon endroit sur ma photo** : place-les avec **📍** (paysage, puis portrait sur un écran tenu debout).
- **Je n'arrive pas à déplacer une tuile** : il faut être administrateur de Home Assistant, et faire un appui long sans bouger.

## 🆕 Nouveautés

- **1.5.0** : nouvelle image par défaut **« Maison et panneaux solaires sur tracker »** (`demo: tracker`), en paysage et en portrait, flux déjà placés.
- **1.4.1** : en portrait, les onglets du panneau Maison passent sur plusieurs lignes et le panneau reste centré.
- **1.4.0** : **puissance souscrite** réglable avec alerte visuelle et sonore et historique des dépassements, tout se règle dans **l'éditeur visuel**, onglets **Batteries** (mode, puissances max, seuils, planning), **Chauffe-eau** (scripts de forçage, programme, interrupteurs), **Borne** (intensité en ampères, marche / arrêt, mode, sources, modes autorisés, planning, voitures) et **Piscine** (pompe automatique, marche forcée, temps restant) dans le panneau Maison.
- **1.3.0** : nouvelle image par défaut **« Maison au bord de la mer »** en **trois ambiances** qui changent toutes seules selon le soleil (`sun.sun`) : plein jour (soleil à plus de 8°), coucher de soleil, puis nuit sous la lune (soleil à moins de −4°). Paysage + portrait, flux déjà placés.
- **1.2.1** : dans l'éditeur visuel, **chaque rubrique se replie** d'un clic sur son titre (état mémorisé, nombre d'éléments affiché).
- **1.2.0** : onglet **Équipements** dans le panneau Maison (pompe de piscine, chauffe-eau, lumières…), le décor de démo s'appelle maintenant **image par défaut**.
- **1.1.0** : **panneau Maison 🏠** avec chauffage (consigne et modes), caméras et compteurs eau / gaz.
- **1.0.1** : tuiles déplaçables au doigt sur téléphone (plus de sélection de texte ni de geste interrompu), **placement par appareil** (téléphone / tablette / ordinateur × paysage / portrait), **alignement magnétique** entre tuiles, plus d'écran noir après l'enregistrement.
- **1.0.0** : **📍 placer les flux en touchant la photo** (paysage et portrait, coudes compris), image portrait dans l'éditeur, flux du portrait indépendants.
- **0.23** : décor **« Maison au pied des montagnes »** (paysage + portrait).
- **0.22.1** : les tuiles déplacées ne se chevauchent plus.
- **0.22** : nouvelle image par défaut avec **version portrait**, flux à angles (`routes`), flux des batteries depuis les tuiles, **tuiles déplaçables**, réserve et charge maxi lues dans un capteur, exemples dans l'éditeur, interrupteur des flux.
- **0.21** : batteries **Zendure** et **Izypower / Isypower** détectées automatiquement, capteurs de charge et de décharge séparés, température sur la tuile.
- **0.20** : panneau Détails en rubriques, bouton Auto / Manuel, textes dans la langue de Home Assistant.
- **0.19** : panneau Détails au style lumineux.
- **0.18** : tuiles lumineuses, jauges batteries en segments.
- **0.17** : puissance sur les flux, heure de fin et repère de réserve des batteries.

## 🖼️ Crédits

Les images par défaut ont été **générées par IA**. Projet non officiel, sans lien avec une marque ou un fabricant.

## 📜 Licence

© 2026 **Biwaire** · [CC BY-NC-SA 4.0](LICENSE) (code, images et textes)

- ✅ **Utiliser, modifier et repartager** gratuitement.
- ✍️ **Citer Biwaire**, avec un lien vers ce dépôt, et **indiquer ce que vous avez modifié**.
- 🔁 Une version modifiée doit rester sous **la même licence** (CC BY-NC-SA 4.0).
- 🚫 **Pas de revente** ni d'usage commercial, sous aucune forme.
- Les marques (Zendure, Izypower / Isypower…) restent à leurs propriétaires. Projet communautaire non officiel, gratuit et sans but lucratif, fait sur notre temps libre.
- Aucune garantie : fourni tel quel, chacun l'utilise sous sa propre responsabilité.

## 🤝 Assistance

Seule la **version officielle** de ce dépôt est suivie. Si tu as modifié le code, vérifie d'abord que le problème existe aussi avec la version officielle non modifiée avant de le signaler : les versions modifiées par d'autres ne sont pas prises en charge.
