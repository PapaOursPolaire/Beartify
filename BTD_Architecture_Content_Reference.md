# BTD — Référentiel de l’architecture Content (Unreal Engine 5)

> **Document de référence de l’arborescence créée par `creer_arborescence_btd.py`.**  
> Ce document décrit la structure actuelle du projet. Il ne propose pas d’ajouter une catégorie `Universe` ou d’étendre le périmètre spatial : la structure reste celle du script.

**Racine Windows :** `C:\UE\BTD\Content`  
**Racine Unreal :** `/Game/`  
**Nombre de chemins déclarés par le script :** 359

## 1. Objectif et règles générales

- `Content` contient les assets importés ou créés pour le jeu : Blueprints, meshes, matériaux, textures, animations, sons, effets, cartes et données.
- Les noms de dossiers sont en anglais, sans espaces ni accents, afin de conserver une convention stable dans le projet.
- Les dossiers sont des catégories de rangement, pas des obligations : un sous-dossier peut rester vide ou ne jamais être utilisé.
- Les ressources propres à un asset restent de préférence près de cet asset ; les ressources réellement partagées vont dans les dossiers `Shared` ou les bibliothèques globales adaptées.
- `Core` regroupe les fondations techniques transversales ; `Gameplay` regroupe les règles et fonctionnalités jouables.
- `Vehicles` contient les assets des véhicules ; `Gameplay/Vehicles` contient leur logique de jeu ; `Effects/Vehicles` contient leurs effets visuels ; `Audio/SFX/Vehicles` contient leurs bruitages.
- `Tests` conserve les prototypes, exemples et contenus de validation tant qu’ils ne sont pas nettoyés et intégrés à la production.
- Les dossiers générés par Unreal hors de `Content` (`Binaries`, `Intermediate`, `Saved`, `DerivedDataCache`, etc.) ne doivent pas être recréés dans cette arborescence.

## 2. Vue d’ensemble de l’arborescence

```text
Content/
├── Audio/
│   ├── Ambience/
│   │   ├── City/
│   │   ├── Interiors/
│   │   ├── Nature/
│   │   ├── Weather/
│   │   └── Industrial/
│   ├── Dialogue/
│   │   ├── Player/
│   │   ├── NPC/
│   │   ├── Enemies/
│   │   └── Radio/
│   ├── Foley/
│   │   ├── Character/
│   │   ├── Clothing/
│   │   ├── Equipment/
│   │   └── Weapons/
│   ├── Music/
│   │   ├── MainTheme/
│   │   ├── Gameplay/
│   │   ├── Combat/
│   │   ├── Exploration/
│   │   ├── Cinematics/
│   │   └── Menu/
│   ├── SFX/
│   │   ├── Character/
│   │   ├── Footsteps/
│   │   │   ├── Concrete/
│   │   │   ├── Dirt/
│   │   │   ├── Glass/
│   │   │   ├── Gravel/
│   │   │   ├── Metal/
│   │   │   ├── Sand/
│   │   │   ├── Snow/
│   │   │   └── Wood/
│   │   ├── Weapons/
│   │   ├── Vehicles/
│   │   ├── Environment/
│   │   ├── UI/
│   │   ├── Impacts/
│   │   └── Mechanics/
│   ├── Voice/
│   │   ├── Player/
│   │   ├── NPC/
│   │   ├── Enemies/
│   │   └── Crowd/
│   ├── Mixes/
│   ├── MetaSounds/
│   └── Shared/
├── Characters/
│   ├── Player/
│   │   ├── Blueprints/
│   │   ├── Meshes/
│   │   ├── Materials/
│   │   ├── Textures/
│   │   └── Data/
│   ├── NPC/
│   │   ├── Civilians/
│   │   ├── Police/
│   │   ├── Workers/
│   │   ├── Vendors/
│   │   └── Data/
│   ├── Enemies/
│   │   ├── Human/
│   │   ├── Creature/
│   │   └── Bosses/
│   ├── Animations/
│   │   ├── Locomotion/
│   │   ├── Traversal/
│   │   ├── Combat/
│   │   ├── Death/
│   │   ├── Interactions/
│   │   ├── Barks/
│   │   ├── Emotes/
│   │   ├── Gestures/
│   │   ├── Greetings/
│   │   ├── Reactions/
│   │   ├── Facial/
│   │   ├── Additive/
│   │   ├── Stealth/
│   │   └── Cinematics/
│   ├── Equipment/
│   │   ├── Backpacks/
│   │   ├── Parachutes/
│   │   ├── Wingsuits/
│   │   ├── ClimbingGear/
│   │   ├── GrapplingHooks/
│   │   ├── DivingGear/
│   │   └── Jetpacks/
│   ├── Accessories/
│   ├── Clothes/
│   │   ├── Tops/
│   │   ├── Bottoms/
│   │   ├── Shoes/
│   │   ├── Gloves/
│   │   └── FullOutfits/
│   ├── Blueprints/
│   ├── Meshes/
│   ├── Materials/
│   ├── Textures/
│   ├── Rigs/
│   ├── Shared/
│   └── Data/
├── Cinematics/
│   ├── Sequences/
│   │   ├── Intro/
│   │   ├── Missions/
│   │   ├── Endings/
│   │   └── WorldEvents/
│   ├── Cameras/
│   ├── Animations/
│   ├── Audio/
│   ├── Lighting/
│   ├── Render/
│   ├── Intros/
│   ├── Missions/
│   └── Shared/
├── Collections/
├── Core/
│   ├── Blueprints/
│   ├── Components/
│   ├── Controllers/
│   ├── GameInstances/
│   ├── GameModes/
│   ├── Input/
│   ├── Interfaces/
│   ├── SaveSystem/
│   ├── Data/
│   ├── Debug/
│   └── Utilities/
├── Developers/
│   └── Collections/
├── Effects/
│   ├── Niagara/
│   │   ├── Systems/
│   │   ├── Emitters/
│   │   └── Modules/
│   ├── Particles/
│   ├── Combat/
│   │   ├── Impacts/
│   │   ├── Muzzle/
│   │   ├── Projectiles/
│   │   └── Trails/
│   ├── Environment/
│   │   ├── Fire/
│   │   ├── Smoke/
│   │   ├── Weather/
│   │   ├── Water/
│   │   └── Dust/
│   ├── Vehicles/
│   │   ├── Exhaust/
│   │   ├── Damage/
│   │   ├── Dust/
│   │   ├── TireSmoke/
│   │   └── WaterSplashes/
│   ├── Decals/
│   ├── PostProcess/
│   ├── Materials/
│   ├── Textures/
│   ├── Shared/
│   └── Tests/
├── Environment/
│   ├── Urban/
│   │   ├── Streets/
│   │   ├── Buildings/
│   │   ├── Roads/
│   │   ├── Sidewalks/
│   │   ├── StreetFurniture/
│   │   └── Signs/
│   ├── Interior/
│   │   ├── Residential/
│   │   ├── Commercial/
│   │   ├── Industrial/
│   │   └── PublicSpaces/
│   ├── Nature/
│   │   ├── Vegetation/
│   │   ├── Trees/
│   │   ├── Rocks/
│   │   ├── Water/
│   │   └── Terrain/
│   ├── Industrial/
│   ├── Cyberpunk/
│   ├── SciFi/
│   ├── Fantasy/
│   ├── Garage/
│   ├── Props/
│   ├── Custom/
│   ├── Materials/
│   ├── Textures/
│   ├── Meshes/
│   ├── Blueprints/
│   └── Shared/
├── Gameplay/
│   ├── AI/
│   │   ├── BehaviorTrees/
│   │   ├── StateTrees/
│   │   ├── Blackboards/
│   │   ├── EQS/
│   │   └── Perception/
│   ├── Driving/
│   ├── Vehicles/
│   │   ├── VehiclePhysics/
│   │   ├── VehicleAI/
│   │   ├── VehicleDamage/
│   │   ├── VehicleInteraction/
│   │   ├── VehicleCustomization/
│   │   ├── VehicleSpawning/
│   │   ├── VehiclePossession/
│   │   └── Interfaces/
│   ├── Combat/
│   ├── Interactions/
│   ├── Inventory/
│   ├── LoadoutSystem/
│   ├── Economy/
│   ├── Progression/
│   ├── Quests/
│   ├── Missions/
│   ├── Stealth/
│   ├── Traversal/
│   ├── WorldEvents/
│   ├── Tuning/
│   ├── Data/
│   └── Shared/
├── Maps/
│   ├── Main/
│   ├── World/
│   ├── Missions/
│   ├── Interiors/
│   ├── Cinematic/
│   ├── Test/
│   ├── Sandbox/
│   └── Lighting/
├── Materials/
│   ├── Master/
│   ├── Functions/
│   ├── Instances/
│   ├── Layers/
│   ├── ParameterCollections/
│   ├── Decals/
│   └── Shared/
├── Tests/
│   ├── CitySampleCrowd/
│   ├── CitySampleVehicles/
│   ├── GrapplingHook/
│   ├── MultiplayerLobby/
│   ├── MultiplayerMovingSystem/
│   ├── SCIFIHoverBoard/
│   ├── ZipBundle/
│   ├── Prototypes/
│   ├── Benchmark/
│   └── Sandbox/
├── Textures/
│   ├── Shared/
│   ├── Noise/
│   ├── Masks/
│   ├── LUTs/
│   └── Utility/
├── UI/
│   ├── HUD/
│   ├── Menus/
│   ├── Inventory/
│   ├── Interaction/
│   ├── Maps/
│   ├── Icons/
│   ├── Widgets/
│   ├── Fonts/
│   ├── Materials/
│   ├── Textures/
│   └── Shared/
├── Vehicles/
│   ├── Ground/
│   │   ├── Cars/
│   │   ├── Motorcycles/
│   │   ├── Trucks/
│   │   ├── Buses/
│   │   ├── Vans/
│   │   ├── OffRoad/
│   │   ├── Emergency/
│   │   ├── Military/
│   │   ├── Construction/
│   │   └── Agricultural/
│   ├── Air/
│   │   ├── Airplanes/
│   │   ├── Helicopters/
│   │   ├── Jets/
│   │   ├── VTOL/
│   │   ├── Gliders/
│   │   ├── Drones/
│   │   └── Ultralights/
│   ├── Water/
│   │   ├── Boats/
│   │   ├── Ships/
│   │   ├── Yachts/
│   │   ├── Sailboats/
│   │   ├── Speedboats/
│   │   ├── JetSkis/
│   │   ├── Submarines/
│   │   └── Amphibious/
│   ├── Rail/
│   │   ├── Trains/
│   │   ├── Trams/
│   │   ├── Metros/
│   │   ├── Monorails/
│   │   └── CableCars/
│   ├── PersonalMobility/
│   │   ├── Bicycles/
│   │   ├── ElectricBikes/
│   │   ├── Scooters/
│   │   ├── ElectricScooters/
│   │   ├── Skateboards/
│   │   ├── Rollerblades/
│   │   └── Segways/
│   ├── SpecialMobility/
│   │   ├── Snowmobiles/
│   │   ├── Hoverboards/
│   │   ├── Hovercrafts/
│   │   └── AmphibiousPlatforms/
│   └── Shared/
│       ├── Meshes/
│       ├── Materials/
│       ├── Textures/
│       ├── Animations/
│       ├── Audio/
│       ├── VFX/
│       └── Data/
└── Weapons/
    ├── Firearms/
    │   ├── Handguns/
    │   ├── SMG/
    │   ├── AssaultRifles/
    │   ├── Shotguns/
    │   ├── SniperRifles/
    │   ├── LMG/
    │   └── Launchers/
    ├── Melee/
    │   ├── Knives/
    │   ├── Blunt/
    │   └── Improvised/
    ├── Explosives/
    │   ├── Grenades/
    │   └── Deployables/
    ├── Attachments/
    │   ├── Optics/
    │   ├── Muzzles/
    │   ├── Grips/
    │   ├── Stocks/
    │   └── Magazines/
    ├── Ammunition/
    ├── Projectiles/
    ├── Skins/
    ├── Animations/
    ├── Audio/
    ├── Blueprints/
    ├── Materials/
    ├── Meshes/
    ├── Textures/
    ├── VFX/
    ├── Data/
    └── Shared/
```

## 3. Rôle des dossiers

Les descriptions ci-dessous précisent le type de contenu attendu. Elles servent de convention d’équipe : elles ne signifient pas que chaque dossier doit contenir un asset dès maintenant.

### `Audio/`

Audio synchronisé ou dédié aux cinématiques.

- **`Audio/Ambience/`** — Boucles et paysages sonores continus qui définissent l’atmosphère d’un lieu ou d’une situation.
- **`Audio/Ambience/City/`** — Ambiances urbaines : circulation lointaine, foule, sirènes et activité de rue.
- **`Audio/Ambience/Interiors/`** — Cartes d’espaces intérieurs séparées ou autonomes.
- **`Audio/Ambience/Nature/`** — Environnements naturels et leurs éléments constitutifs.
- **`Audio/Ambience/Weather/`** — Effets météorologiques visuels : pluie, neige, brouillard et tempêtes.
- **`Audio/Ambience/Industrial/`** — Intérieurs industriels : ateliers, usines et zones techniques.
- **`Audio/Dialogue/`** — Ressources de dialogue parlé, répliques et lignes vocales organisées par source.
- **`Audio/Dialogue/Player/`** — Dialogues et répliques parlées du personnage joueur.
- **`Audio/Dialogue/NPC/`** — Dialogues et répliques parlées des personnages non-joueurs.
- **`Audio/Dialogue/Enemies/`** — Dialogues, menaces et répliques parlées des adversaires.
- **`Audio/Dialogue/Radio/`** — Dialogues et communications transmis par radio.
- **`Audio/Foley/`** — Sons synchronisés aux mouvements et manipulations visibles des personnages ou objets.
- **`Audio/Foley/Character/`** — Foley des mouvements corporels et actions du personnage.
- **`Audio/Foley/Clothing/`** — Frottements et mouvements des vêtements et tissus.
- **`Audio/Foley/Equipment/`** — Équipements portés ou manipulés par les personnages.
- **`Audio/Foley/Weapons/`** — Sons de manipulation des armes : sortie, rechargement, manipulation et rangement.
- **`Audio/Music/`** — Musiques du jeu, classées par fonction ou contexte.
- **`Audio/Music/MainTheme/`** — Thème musical principal et ses variantes officielles.
- **`Audio/Music/Gameplay/`** — Systèmes qui portent les règles, boucles et fonctionnalités jouables.
- **`Audio/Music/Combat/`** — Règles et systèmes de combat : dégâts, ciblage, états et résolution des affrontements.
- **`Audio/Music/Exploration/`** — Musique d’exploration, de découverte et de déplacement.
- **`Audio/Music/Cinematics/`** — Ressources dédiées à la réalisation des séquences narratives et mises en scène.
- **`Audio/Music/Menu/`** — Musique des menus et écrans non jouables.
- **`Audio/SFX/`** — Effets sonores ponctuels déclenchés par le gameplay ou les événements.
- **`Audio/SFX/Character/`** — Foley des mouvements corporels et actions du personnage.
- **`Audio/SFX/Footsteps/`** — Sons de pas, classés selon le matériau de surface.
- **`Audio/SFX/Footsteps/Concrete/`** — Pas sur béton et surfaces cimentées.
- **`Audio/SFX/Footsteps/Dirt/`** — Pas sur terre et sol meuble.
- **`Audio/SFX/Footsteps/Glass/`** — Pas sur verre ou surfaces vitrées.
- **`Audio/SFX/Footsteps/Gravel/`** — Pas sur gravier et petits cailloux.
- **`Audio/SFX/Footsteps/Metal/`** — Pas sur métal et surfaces métalliques.
- **`Audio/SFX/Footsteps/Sand/`** — Pas sur sable.
- **`Audio/SFX/Footsteps/Snow/`** — Pas sur neige et surfaces enneigées.
- **`Audio/SFX/Footsteps/Wood/`** — Pas sur bois et planchers en bois.
- **`Audio/SFX/Weapons/`** — Sons de manipulation des armes : sortie, rechargement, manipulation et rangement.
- **`Audio/SFX/Vehicles/`** — Assets des véhicules : modèles, matériaux, textures, animations et données visuelles.
- **`Audio/SFX/Environment/`** — Environnements construits, naturels et modulaires utilisés dans les niveaux.
- **`Audio/SFX/UI/`** — Ressources de l’interface utilisateur.
- **`Audio/SFX/Impacts/`** — Effets visuels d’impact et de collision.
- **`Audio/SFX/Mechanics/`** — Sons mécaniques : mécanismes, engrenages, portes, leviers et dispositifs.
- **`Audio/Voice/`** — Enregistrements vocaux hors dialogue structuré ou banques vocales générales.
- **`Audio/Voice/Player/`** — Banques de voix et vocalisations du personnage joueur.
- **`Audio/Voice/NPC/`** — Banques de voix et vocalisations des personnages non-joueurs.
- **`Audio/Voice/Enemies/`** — Banques de voix et vocalisations des adversaires.
- **`Audio/Voice/Crowd/`** — Banques de voix de foule et réactions collectives.
- **`Audio/Mixes/`** — Snapshots, réglages et configurations de mixage audio.
- **`Audio/MetaSounds/`** — Assets MetaSound et composants de génération audio procédurale.
- **`Audio/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Characters/`

Personnages jouables et non-jouables, leurs ressources visuelles, animations et données.

- **`Characters/Player/`** — Ressources du personnage contrôlé par le joueur.
- **`Characters/Player/Blueprints/`** — Blueprints des armes et de leurs comportements spécifiques.
- **`Characters/Player/Meshes/`** — Maillages du personnage joueur : corps, parties et éléments géométriques.
- **`Characters/Player/Materials/`** — Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.
- **`Characters/Player/Textures/`** — Textures génériques réellement partagées et utilitaires.
- **`Characters/Player/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.
- **`Characters/NPC/`** — Dialogues des personnages non-joueurs.
- **`Characters/NPC/Civilians/`** — Personnages civils et population non spécialisée.
- **`Characters/NPC/Police/`** — Personnages appartenant aux forces de police et sécurité.
- **`Characters/NPC/Workers/`** — Personnages représentant des métiers et activités professionnelles.
- **`Characters/NPC/Vendors/`** — Commerçants, vendeurs et personnages tenant un point de vente.
- **`Characters/NPC/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.
- **`Characters/Enemies/`** — Dialogues, cris et répliques des adversaires.
- **`Characters/Enemies/Human/`** — Adversaires humains.
- **`Characters/Enemies/Creature/`** — Adversaires non humains et créatures.
- **`Characters/Enemies/Bosses/`** — Adversaires majeurs et boss.
- **`Characters/Animations/`** — Animations propres aux véhicules : pièces mobiles, éléments articulés et mouvements mécaniques.
- **`Characters/Animations/Locomotion/`** — Déplacements de base : marche, course, sprint, arrêt et transitions.
- **`Characters/Animations/Traversal/`** — Mécaniques jouables de déplacement et de franchissement.
- **`Characters/Animations/Combat/`** — Règles et systèmes de combat : dégâts, ciblage, états et résolution des affrontements.
- **`Characters/Animations/Death/`** — Animations de mort et transitions associées.
- **`Characters/Animations/Interactions/`** — Logique des interactions entre le joueur, les personnages et le monde.
- **`Characters/Animations/Barks/`** — Courtes performances vocales ou gestuelles contextuelles (alertes, exclamations, réactions brèves).
- **`Characters/Animations/Emotes/`** — Emotes et expressions corporelles volontairement déclenchées.
- **`Characters/Animations/Gestures/`** — Gestes de communication : pointer, faire signe, ordonner, saluer de la main, etc.
- **`Characters/Animations/Greetings/`** — Animations de salutation et d’accueil.
- **`Characters/Animations/Reactions/`** — Réactions à des événements, stimuli, surprises ou actions du joueur.
- **`Characters/Animations/Facial/`** — Animations faciales, expressions et mouvements du visage.
- **`Characters/Animations/Additive/`** — Animations additives superposées à une animation de base, sans remplacer toute la pose.
- **`Characters/Animations/Stealth/`** — Règles de discrétion : visibilité, bruit, détection et états d’alerte.
- **`Characters/Animations/Cinematics/`** — Ressources dédiées à la réalisation des séquences narratives et mises en scène.
- **`Characters/Equipment/`** — Équipements portés ou manipulés par les personnages.
- **`Characters/Equipment/Backpacks/`** — Sacs à dos et équipements de portage.
- **`Characters/Equipment/Parachutes/`** — Parachutes et éléments associés.
- **`Characters/Equipment/Wingsuits/`** — Combinaisons de vol portées par le personnage.
- **`Characters/Equipment/ClimbingGear/`** — Équipements d’escalade et de progression verticale.
- **`Characters/Equipment/GrapplingHooks/`** — Lance-grappins et équipements de traction par câble.
- **`Characters/Equipment/DivingGear/`** — Équipements de plongée et de respiration sous l’eau.
- **`Characters/Equipment/Jetpacks/`** — Propulseurs individuels et sacs à réaction.
- **`Characters/Accessories/`** — Accessoires de personnage qui ne relèvent pas des vêtements principaux.
- **`Characters/Clothes/`** — Vêtements et tenues du personnage.
- **`Characters/Clothes/Tops/`** — Vêtements du haut du corps.
- **`Characters/Clothes/Bottoms/`** — Pantalons, shorts et vêtements du bas du corps.
- **`Characters/Clothes/Shoes/`** — Chaussures et bottes.
- **`Characters/Clothes/Gloves/`** — Gants.
- **`Characters/Clothes/FullOutfits/`** — Tenues complètes assemblées ou variantes de costumes.
- **`Characters/Blueprints/`** — Blueprints des armes et de leurs comportements spécifiques.
- **`Characters/Meshes/`** — Maillages du personnage joueur : corps, parties et éléments géométriques.
- **`Characters/Materials/`** — Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.
- **`Characters/Textures/`** — Textures génériques réellement partagées et utilitaires.
- **`Characters/Rigs/`** — Squelettes, rigs, contrôles et ressources de préparation à l’animation.
- **`Characters/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.
- **`Characters/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.

### `Cinematics/`

Ressources dédiées à la réalisation des séquences narratives et mises en scène.

- **`Cinematics/Sequences/`** — Level Sequences et séquences de mise en scène.
- **`Cinematics/Sequences/Intro/`** — Séquences d’introduction et ouverture du jeu ou d’un chapitre.
- **`Cinematics/Sequences/Missions/`** — Systèmes et données propres aux missions et à leur déroulement.
- **`Cinematics/Sequences/Endings/`** — Séquences de conclusion et fins.
- **`Cinematics/Sequences/WorldEvents/`** — Événements dynamiques ou scénarisés à l’échelle du monde.
- **`Cinematics/Cameras/`** — Caméras cinématiques, rigs et réglages de prise de vue.
- **`Cinematics/Animations/`** — Animations propres aux véhicules : pièces mobiles, éléments articulés et mouvements mécaniques.
- **`Cinematics/Audio/`** — Pistes, sons et ressources audio synchronisés aux séquences cinématiques.
- **`Cinematics/Lighting/`** — Cartes et scènes dédiées aux tests ou configurations d’éclairage.
- **`Cinematics/Render/`** — Rendus, sorties et éléments de préparation au rendu cinématique.
- **`Cinematics/Intros/`** — Ressources liées aux introductions, hors séquences déjà classées dans Sequences.
- **`Cinematics/Missions/`** — Systèmes et données propres aux missions et à leur déroulement.
- **`Cinematics/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Collections/`

Collections de l’éditeur pour regrouper rapidement des assets ; ce dossier n’est pas une catégorie de production.


### `Core/`

Fondations techniques transversales du jeu, indépendantes d’une fonctionnalité métier précise.

- **`Core/Blueprints/`** — Blueprints des armes et de leurs comportements spécifiques.
- **`Core/Components/`** — Composants réutilisables attachables à différents acteurs.
- **`Core/Controllers/`** — Contrôleurs génériques du joueur ou de l’IA.
- **`Core/GameInstances/`** — Logique et données persistantes à l’échelle de l’instance du jeu.
- **`Core/GameModes/`** — Règles et configuration des modes de jeu.
- **`Core/Input/`** — Actions, mappings et configuration du système d’entrée.
- **`Core/Interfaces/`** — Interfaces et contrats utilisés par les systèmes de véhicules.
- **`Core/SaveSystem/`** — Sauvegarde, chargement, sérialisation et gestion des données de progression persistantes.
- **`Core/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.
- **`Core/Debug/`** — Outils de diagnostic, visualisation et débogage.
- **`Core/Utilities/`** — Fonctions utilitaires et bibliothèques techniques transversales.

### `Developers/`

Espace de travail personnel des développeurs ; ne pas y placer les assets validés de production.

- **`Developers/Collections/`** — Collections de l’éditeur pour regrouper rapidement des assets ; ce dossier n’est pas une catégorie de production.

### `Effects/`

Effets visuels et ressources nécessaires à leur création.

- **`Effects/Niagara/`** — Contenu du système Niagara d’effets particulaires.
- **`Effects/Niagara/Systems/`** — Niagara Systems prêts à être utilisés dans le jeu.
- **`Effects/Niagara/Emitters/`** — Niagara Emitters réutilisables.
- **`Effects/Niagara/Modules/`** — Modules Niagara personnalisés et briques de comportement.
- **`Effects/Particles/`** — Systèmes particulaires legacy ou autres ressources de particules hors Niagara.
- **`Effects/Combat/`** — Règles et systèmes de combat : dégâts, ciblage, états et résolution des affrontements.
- **`Effects/Combat/Impacts/`** — Effets visuels d’impact et de collision.
- **`Effects/Combat/Muzzle/`** — Flashs de bouche et effets visuels de tir.
- **`Effects/Combat/Projectiles/`** — Projectiles et objets physiques tirés par les armes.
- **`Effects/Combat/Trails/`** — Traînées visuelles de projectiles, mouvements et armes.
- **`Effects/Environment/`** — Environnements construits, naturels et modulaires utilisés dans les niveaux.
- **`Effects/Environment/Fire/`** — Effets de feu et flammes.
- **`Effects/Environment/Smoke/`** — Effets de fumée et panaches.
- **`Effects/Environment/Weather/`** — Effets météorologiques visuels : pluie, neige, brouillard et tempêtes.
- **`Effects/Environment/Water/`** — Véhicules et embarcations nautiques.
- **`Effects/Environment/Dust/`** — Poussière soulevée par les mouvements ou événements.
- **`Effects/Vehicles/`** — Assets des véhicules : modèles, matériaux, textures, animations et données visuelles.
- **`Effects/Vehicles/Exhaust/`** — Effets visuels d’échappement et émissions des véhicules.
- **`Effects/Vehicles/Damage/`** — Effets visuels associés aux dégâts des véhicules.
- **`Effects/Vehicles/Dust/`** — Poussière soulevée par les mouvements ou événements.
- **`Effects/Vehicles/TireSmoke/`** — Fumée et particules produites par les pneus.
- **`Effects/Vehicles/WaterSplashes/`** — Éclaboussures produites par les véhicules dans l’eau.
- **`Effects/Decals/`** — Decals projetés sur les surfaces : impacts, salissures, marquages et traces.
- **`Effects/PostProcess/`** — Matériaux et réglages de post-traitement de l’image.
- **`Effects/Materials/`** — Matériaux nécessaires à la création ou au rendu des effets visuels.
- **`Effects/Textures/`** — Textures utilisées par les systèmes d’effets visuels.
- **`Effects/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.
- **`Effects/Tests/`** — Projets, packs et expériences de référence conservés à des fins d’essai ou de validation.

### `Environment/`

Environnements construits, naturels et modulaires utilisés dans les niveaux.

- **`Environment/Urban/`** — Ensembles et éléments d’environnement urbain.
- **`Environment/Urban/Streets/`** — Éléments de rue et composition des espaces de circulation urbaine.
- **`Environment/Urban/Buildings/`** — Bâtiments et éléments architecturaux urbains.
- **`Environment/Urban/Roads/`** — Routes, chaussées et éléments de voirie.
- **`Environment/Urban/Sidewalks/`** — Trottoirs, bordures et cheminements piétons.
- **`Environment/Urban/StreetFurniture/`** — Mobilier urbain : bancs, poteaux, abribus, barrières, etc.
- **`Environment/Urban/Signs/`** — Panneaux, signalétique et éléments de signalisation.
- **`Environment/Interior/`** — Environnements intérieurs et ensembles architecturaux d’intérieur.
- **`Environment/Interior/Residential/`** — Intérieurs résidentiels : maisons, appartements et logements.
- **`Environment/Interior/Commercial/`** — Intérieurs commerciaux : magasins, bureaux et espaces de vente.
- **`Environment/Interior/Industrial/`** — Intérieurs industriels : ateliers, usines et zones techniques.
- **`Environment/Interior/PublicSpaces/`** — Espaces intérieurs publics : halls, gares, bâtiments collectifs.
- **`Environment/Nature/`** — Environnements naturels et leurs éléments constitutifs.
- **`Environment/Nature/Vegetation/`** — Végétation basse et éléments végétaux génériques.
- **`Environment/Nature/Trees/`** — Arbres et variantes.
- **`Environment/Nature/Rocks/`** — Rochers, pierres et formations rocheuses.
- **`Environment/Nature/Water/`** — Véhicules et embarcations nautiques.
- **`Environment/Nature/Terrain/`** — Sols, reliefs et ressources de terrain.
- **`Environment/Industrial/`** — Intérieurs industriels : ateliers, usines et zones techniques.
- **`Environment/Cyberpunk/`** — Ensembles d’environnement à esthétique cyberpunk ; classification artistique, pas une catégorie technique.
- **`Environment/SciFi/`** — Ensembles d’environnement de science-fiction.
- **`Environment/Fantasy/`** — Ensembles d’environnement à esthétique fantasy.
- **`Environment/Garage/`** — Environnement et éléments dédiés aux garages et ateliers automobiles.
- **`Environment/Props/`** — Objets de décor indépendants ou réutilisables.
- **`Environment/Custom/`** — Environnements spécifiques ou temporaires qui ne correspondent pas encore à une famille standard.
- **`Environment/Materials/`** — Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.
- **`Environment/Textures/`** — Textures génériques réellement partagées et utilitaires.
- **`Environment/Meshes/`** — Maillages du personnage joueur : corps, parties et éléments géométriques.
- **`Environment/Blueprints/`** — Blueprints des armes et de leurs comportements spécifiques.
- **`Environment/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Gameplay/`

Systèmes qui portent les règles, boucles et fonctionnalités jouables.

- **`Gameplay/AI/`** — Comportements et systèmes d’intelligence artificielle.
- **`Gameplay/AI/BehaviorTrees/`** — Behavior Trees pilotant les comportements des agents.
- **`Gameplay/AI/StateTrees/`** — StateTrees décrivant les états et transitions des agents.
- **`Gameplay/AI/Blackboards/`** — Blackboards contenant les données partagées des comportements IA.
- **`Gameplay/AI/EQS/`** — Environment Query System : requêtes spatiales utilisées par l’IA pour choisir des positions ou éléments.
- **`Gameplay/AI/Perception/`** — Détection et perception des stimuli par les agents IA.
- **`Gameplay/Driving/`** — Logique de conduite et fonctionnalités générales de pilotage.
- **`Gameplay/Vehicles/`** — Logique et systèmes de gameplay des véhicules : conduite, possession, dégâts, interaction et apparition. Les meshes et textures restent dans `Vehicles/`.
- **`Gameplay/Vehicles/VehiclePhysics/`** — Comportement physique, simulation et réglages physiques des véhicules.
- **`Gameplay/Vehicles/VehicleAI/`** — Comportements autonomes et conduite contrôlée par l’IA.
- **`Gameplay/Vehicles/VehicleDamage/`** — Calcul et gestion des dégâts fonctionnels des véhicules.
- **`Gameplay/Vehicles/VehicleInteraction/`** — Entrée/sortie, interaction et utilisation des véhicules par les personnages.
- **`Gameplay/Vehicles/VehicleCustomization/`** — Personnalisation fonctionnelle et configuration des véhicules.
- **`Gameplay/Vehicles/VehicleSpawning/`** — Création, apparition et gestion du spawn des véhicules.
- **`Gameplay/Vehicles/VehiclePossession/`** — Possession et transfert de contrôle entre personnage et véhicule.
- **`Gameplay/Vehicles/Interfaces/`** — Interfaces et contrats utilisés par les systèmes de véhicules.
- **`Gameplay/Combat/`** — Règles et systèmes de combat : dégâts, ciblage, états et résolution des affrontements.
- **`Gameplay/Interactions/`** — Logique des interactions entre le joueur, les personnages et le monde.
- **`Gameplay/Inventory/`** — Écrans et widgets de l’inventaire.
- **`Gameplay/LoadoutSystem/`** — Équipement sélectionné avant ou pendant une activité : armes, objets et configurations.
- **`Gameplay/Economy/`** — Échanges, monnaies, prix, récompenses et règles économiques.
- **`Gameplay/Progression/`** — Progression du joueur : déblocages, expérience, niveaux et états de progression.
- **`Gameplay/Quests/`** — Logique des quêtes, objectifs, conditions et suivi.
- **`Gameplay/Missions/`** — Systèmes et données propres aux missions et à leur déroulement.
- **`Gameplay/Stealth/`** — Règles de discrétion : visibilité, bruit, détection et états d’alerte.
- **`Gameplay/Traversal/`** — Mécaniques jouables de déplacement et de franchissement.
- **`Gameplay/WorldEvents/`** — Événements dynamiques ou scénarisés à l’échelle du monde.
- **`Gameplay/Tuning/`** — Réglages et équilibrage des paramètres de gameplay.
- **`Gameplay/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.
- **`Gameplay/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Maps/`

Interface cartographique et éléments de navigation visuelle.

- **`Maps/Main/`** — Carte principale ou niveaux constituant l’entrée principale du jeu.
- **`Maps/World/`** — Cartes et sous-niveaux représentant les espaces du monde.
- **`Maps/Missions/`** — Systèmes et données propres aux missions et à leur déroulement.
- **`Maps/Interiors/`** — Cartes d’espaces intérieurs séparées ou autonomes.
- **`Maps/Cinematic/`** — Cartes dédiées aux séquences cinématiques.
- **`Maps/Test/`** — Cartes de test ciblées pour valider une fonctionnalité.
- **`Maps/Sandbox/`** — Espace isolé pour essais sans engagement envers la production.
- **`Maps/Lighting/`** — Cartes et scènes dédiées aux tests ou configurations d’éclairage.

### `Materials/`

Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.

- **`Materials/Master/`** — Matériaux maîtres servant de base aux instances.
- **`Materials/Functions/`** — Material Functions réutilisables.
- **`Materials/Instances/`** — Material Instances configurées à partir des matériaux maîtres.
- **`Materials/Layers/`** — Material Layers et fonctions de composition de matériaux.
- **`Materials/ParameterCollections/`** — Material Parameter Collections partagées.
- **`Materials/Decals/`** — Decals projetés sur les surfaces : impacts, salissures, marquages et traces.
- **`Materials/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Tests/`

Projets, packs et expériences de référence conservés à des fins d’essai ou de validation.

- **`Tests/CitySampleCrowd/`** — Contenu d’essai lié au système de foule City Sample.
- **`Tests/CitySampleVehicles/`** — Contenu d’essai lié aux véhicules City Sample.
- **`Tests/GrapplingHook/`** — Prototype ou exemple de grappin conservé pour étude et validation.
- **`Tests/MultiplayerLobby/`** — Prototype ou exemple de lobby multijoueur.
- **`Tests/MultiplayerMovingSystem/`** — Prototype ou exemple de système de déplacement multijoueur.
- **`Tests/SCIFIHoverBoard/`** — Prototype ou exemple de hoverboard de science-fiction.
- **`Tests/ZipBundle/`** — Contenu importé depuis un bundle ZIP, à examiner avant intégration en production.
- **`Tests/Prototypes/`** — Fonctionnalités et assets expérimentaux en cours de prototypage.
- **`Tests/Benchmark/`** — Scènes et ressources de mesure de performances.
- **`Tests/Sandbox/`** — Espace isolé pour essais sans engagement envers la production.

### `Textures/`

Textures génériques réellement partagées et utilitaires.

- **`Textures/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.
- **`Textures/Noise/`** — Textures de bruit procédural et motifs de bruit réutilisables.
- **`Textures/Masks/`** — Masques et textures de contrôle en niveaux de gris ou canaux dédiés.
- **`Textures/LUTs/`** — Look-Up Tables utilisées pour la correction colorimétrique.
- **`Textures/Utility/`** — Textures utilitaires : gradients, rampes, patterns et données visuelles.

### `UI/`

Ressources de l’interface utilisateur.

- **`UI/HUD/`** — Éléments du HUD affichés pendant le jeu.
- **`UI/Menus/`** — Écrans de menu et navigation hors gameplay.
- **`UI/Inventory/`** — Écrans et widgets de l’inventaire.
- **`UI/Interaction/`** — Indications et interfaces d’interaction contextuelle.
- **`UI/Maps/`** — Widgets, icônes et éléments d’interface associés à la carte et à la navigation.
- **`UI/Icons/`** — Icônes de l’interface.
- **`UI/Widgets/`** — Widgets UMG réutilisables et composants d’interface.
- **`UI/Fonts/`** — Polices et ressources typographiques.
- **`UI/Materials/`** — Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.
- **`UI/Textures/`** — Textures génériques réellement partagées et utilitaires.
- **`UI/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

### `Vehicles/`

Assets des véhicules : modèles, matériaux, textures, animations et données visuelles.

- **`Vehicles/Ground/`** — Véhicules terrestres.
- **`Vehicles/Ground/Cars/`** — Voitures particulières et automobiles légères.
- **`Vehicles/Ground/Motorcycles/`** — Motos et deux-roues motorisés.
- **`Vehicles/Ground/Trucks/`** — Camions et véhicules lourds de transport.
- **`Vehicles/Ground/Buses/`** — Autobus et autocars.
- **`Vehicles/Ground/Vans/`** — Fourgonnettes et véhicules utilitaires légers.
- **`Vehicles/Ground/OffRoad/`** — Véhicules conçus pour les terrains non goudronnés.
- **`Vehicles/Ground/Emergency/`** — Véhicules de secours et services d’urgence.
- **`Vehicles/Ground/Military/`** — Véhicules militaires terrestres.
- **`Vehicles/Ground/Construction/`** — Engins et véhicules de chantier.
- **`Vehicles/Ground/Agricultural/`** — Tracteurs et véhicules agricoles.
- **`Vehicles/Air/`** — Véhicules aériens.
- **`Vehicles/Air/Airplanes/`** — Avions à voilure fixe.
- **`Vehicles/Air/Helicopters/`** — Hélicoptères.
- **`Vehicles/Air/Jets/`** — Avions à réaction et jets.
- **`Vehicles/Air/VTOL/`** — Aéronefs à décollage et atterrissage verticaux.
- **`Vehicles/Air/Gliders/`** — Planeurs et aéronefs sans propulsion principale.
- **`Vehicles/Air/Drones/`** — Drones et appareils aériens sans pilote.
- **`Vehicles/Air/Ultralights/`** — Aéronefs ultralégers.
- **`Vehicles/Water/`** — Véhicules et embarcations nautiques.
- **`Vehicles/Water/Boats/`** — Bateaux génériques ne relevant pas d’une sous-catégorie plus précise.
- **`Vehicles/Water/Ships/`** — Navires et bâtiments de grande taille.
- **`Vehicles/Water/Yachts/`** — Yachts et bateaux de plaisance haut de gamme.
- **`Vehicles/Water/Sailboats/`** — Voiliers.
- **`Vehicles/Water/Speedboats/`** — Bateaux rapides et vedettes.
- **`Vehicles/Water/JetSkis/`** — Véhicules nautiques individuels à propulsion mécanique.
- **`Vehicles/Water/Submarines/`** — Sous-marins et véhicules submersibles.
- **`Vehicles/Water/Amphibious/`** — Véhicules capables d’évoluer sur terre et sur l’eau.
- **`Vehicles/Rail/`** — Véhicules guidés par une infrastructure ferroviaire ou assimilée.
- **`Vehicles/Rail/Trains/`** — Trains et matériel ferroviaire.
- **`Vehicles/Rail/Trams/`** — Tramways.
- **`Vehicles/Rail/Metros/`** — Rames de métro.
- **`Vehicles/Rail/Monorails/`** — Véhicules de monorail.
- **`Vehicles/Rail/CableCars/`** — Véhicules tractés par câble : téléphériques et assimilés.
- **`Vehicles/PersonalMobility/`** — Moyens de mobilité individuelle non classés comme voitures ou véhicules lourds.
- **`Vehicles/PersonalMobility/Bicycles/`** — Vélos classiques.
- **`Vehicles/PersonalMobility/ElectricBikes/`** — Vélos à assistance électrique.
- **`Vehicles/PersonalMobility/Scooters/`** — Scooters motorisés.
- **`Vehicles/PersonalMobility/ElectricScooters/`** — Trottinettes électriques.
- **`Vehicles/PersonalMobility/Skateboards/`** — Skateboards et planches à roulettes.
- **`Vehicles/PersonalMobility/Rollerblades/`** — Rollers et patins en ligne.
- **`Vehicles/PersonalMobility/Segways/`** — Engins électriques personnels de type gyropode.
- **`Vehicles/SpecialMobility/`** — Moyens de déplacement spécialisés ou atypiques.
- **`Vehicles/SpecialMobility/Snowmobiles/`** — Motoneiges.
- **`Vehicles/SpecialMobility/Hoverboards/`** — Planches ou plateformes de mobilité en lévitation.
- **`Vehicles/SpecialMobility/Hovercrafts/`** — Aéroglisseurs.
- **`Vehicles/SpecialMobility/AmphibiousPlatforms/`** — Plateformes spécialisées amphibies.
- **`Vehicles/Shared/`** — Ressources communes à plusieurs véhicules, sans être propres à un modèle particulier.
- **`Vehicles/Shared/Meshes/`** — Maillages du personnage joueur : corps, parties et éléments géométriques.
- **`Vehicles/Shared/Materials/`** — Bibliothèque des matériaux réellement mutualisés entre plusieurs familles d’assets.
- **`Vehicles/Shared/Textures/`** — Textures génériques réellement partagées et utilitaires.
- **`Vehicles/Shared/Animations/`** — Animations propres aux véhicules : pièces mobiles, éléments articulés et mouvements mécaniques.
- **`Vehicles/Shared/Audio/`** — Audio synchronisé ou dédié aux cinématiques.
- **`Vehicles/Shared/VFX/`** — Effets visuels réutilisables propres aux assets de véhicules.
- **`Vehicles/Shared/Data/`** — Données, paramètres et Data Assets du personnage ou de cette catégorie.

### `Weapons/`

Sons de manipulation des armes : sortie, rechargement, manipulation et rangement.

- **`Weapons/Firearms/`** — Armes à feu.
- **`Weapons/Firearms/Handguns/`** — Armes de poing.
- **`Weapons/Firearms/SMG/`** — Pistolets-mitrailleurs.
- **`Weapons/Firearms/AssaultRifles/`** — Fusils d’assaut.
- **`Weapons/Firearms/Shotguns/`** — Fusils à pompe.
- **`Weapons/Firearms/SniperRifles/`** — Fusils de précision.
- **`Weapons/Firearms/LMG/`** — Mitrailleuses légères.
- **`Weapons/Firearms/Launchers/`** — Lanceurs et armes tirant des projectiles lourds.
- **`Weapons/Melee/`** — Armes de corps à corps.
- **`Weapons/Melee/Knives/`** — Couteaux et lames courtes.
- **`Weapons/Melee/Blunt/`** — Armes contondantes.
- **`Weapons/Melee/Improvised/`** — Armes improvisées.
- **`Weapons/Explosives/`** — Armes et dispositifs explosifs représentés dans le jeu.
- **`Weapons/Explosives/Grenades/`** — Grenades et variantes.
- **`Weapons/Explosives/Deployables/`** — Dispositifs déployables liés à l’arsenal.
- **`Weapons/Attachments/`** — Accessoires et pièces adaptables aux armes.
- **`Weapons/Attachments/Optics/`** — Viseurs et optiques.
- **`Weapons/Attachments/Muzzles/`** — Accessoires de bouche de canon.
- **`Weapons/Attachments/Grips/`** — Poignées et poignées avant.
- **`Weapons/Attachments/Stocks/`** — Crosse et éléments d’appui.
- **`Weapons/Attachments/Magazines/`** — Chargeurs.
- **`Weapons/Ammunition/`** — Données et assets de types de munitions.
- **`Weapons/Projectiles/`** — Projectiles et objets physiques tirés par les armes.
- **`Weapons/Skins/`** — Variantes cosmétiques et habillages d’armes.
- **`Weapons/Animations/`** — Animations de manipulation et d’utilisation des armes.
- **`Weapons/Audio/`** — Bruitages spécifiques aux armes lorsqu’ils sont dédiés à une arme ou à une famille d’armes ; les sons génériques vont dans `Audio/SFX/Weapons/`.
- **`Weapons/Blueprints/`** — Blueprints de fonctionnement et d’intégration des armes.
- **`Weapons/Materials/`** — Matériaux propres aux armes.
- **`Weapons/Meshes/`** — Maillages des armes et de leurs composants.
- **`Weapons/Textures/`** — Textures propres aux armes.
- **`Weapons/VFX/`** — Effets visuels spécifiques aux armes ; les effets génériques de combat vont dans `Effects/Combat/`.
- **`Weapons/Data/`** — Données et paramètres des armes : caractéristiques, configuration et Data Assets.
- **`Weapons/Shared/`** — Ressources de cette famille réutilisées par plusieurs assets, sans propriétaire unique.

## 4. Où ranger un asset ? — règles de décision

| Ressource | Emplacement de référence |
|---|---|
| Modèle 3D d’un véhicule | `Vehicles/<Famille>/<Type>/<Asset>/Meshes` (créer le sous-dossier local si nécessaire) |
| Logique de conduite ou de dégâts d’un véhicule | `Gameplay/Vehicles/` |
| Effet visuel d’échappement réutilisable | `Effects/Vehicles/Exhaust/` |
| Bruitage de moteur ou de véhicule | `Audio/SFX/Vehicles/` |
| Animation du personnage | `Characters/Animations/<Catégorie>/` |
| Équipement porté par le personnage | `Characters/Equipment/<Type>/` |
| Arme et ses assets propres | `Weapons/<Catégorie>/` |
| Widget HUD | `UI/HUD/` |
| Carte jouable | `Maps/` et sous-catégorie correspondante |
| Séquence narrative | `Cinematics/Sequences/` |
| Matériau partagé par plusieurs familles | `Materials/Shared/` |
| Texture générique réellement partagée | `Textures/Shared/` |
| Pack tiers, prototype ou contenu d’essai | `Tests/<NomDuPack>/` |

**Principe :** conserver une seule source de vérité pour chaque asset. Les autres systèmes doivent référencer cet asset plutôt que d’en conserver des copies divergentes.

## 5. Règles de maintenance de l’arborescence

1. Créer un nouveau dossier seulement lorsqu’un volume réel d’assets le justifie ou qu’une séparation claire est nécessaire.
2. Ne pas créer de doublons de catégories (par exemple un même son moteur dans `Vehicles` et `Audio`).
3. Ne pas déplacer les assets Unreal avec l’Explorateur Windows : utiliser le Content Browser ou les outils Unreal afin de préserver les références.
4. Avant de déplacer un pack de `Tests` vers la production, vérifier les licences, dépendances, noms, références, performances et qualité des assets.
5. Les dossiers `Shared` doivent rester réservés aux ressources réellement communes à plusieurs assets d’une même famille.
6. Conserver `Collections` pour les collections de l’éditeur et `Developers` pour les espaces de travail personnels ; ne pas y placer les ressources finales communes.

## 6. Convention de structure interne d’un asset

Lorsqu’un asset complexe nécessite plusieurs types de ressources, il peut recevoir ses propres sous-dossiers. Ne créer que ceux qui sont utiles :

```text
<AssetName>/
├── Blueprints/
├── Meshes/
├── Materials/
├── Textures/
├── Animations/
├── Audio/
├── VFX/
├── Physics/
└── Data/
```

Cette convention est indicative et ne fait pas partie des 359 chemins créés par le script. Elle permet de garder ensemble les ressources propres à un asset sans multiplier les dossiers vides.

## 7. Périmètre du document

Ce référentiel correspond à la structure actuellement définie dans le script `creer_arborescence_btd.py`. Il décrit l’organisation terrestre et générale actuellement retenue. Les éventuelles extensions futures (par exemple un univers galactique) devront faire l’objet d’une décision et d’une version distincte du référentiel ; elles ne sont pas incluses ici.
