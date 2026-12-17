# Registre AR multifonction — Flot ASIC complet en CMOS 65 nm

> Conception d'un registre d'adresse (AR) multifonction de 4 bits, de la description **VHDL** jusqu'au **layout** physique, en suivant le flot numérique **RTL → GDS** de Cadence avec la technologie **TSMC 65 nm**.

![VHDL](https://img.shields.io/badge/VHDL-RTL-blue)
![Cadence Genus](https://img.shields.io/badge/Synthèse-Cadence%20Genus-c4122f)
![Cadence Innovus](https://img.shields.io/badge/P%26R-Cadence%20Innovus-c4122f)
![NCSim](https://img.shields.io/badge/Simulation-NCSim%20%2F%20SimVision-555)
![TSMC 65nm](https://img.shields.io/badge/Techno-TSMC%2065%20nm-0a7d3c)

Projet de conception réalisé en équipe de quatre : **Bekobo Nguedi Ariel Toussaint**, **Fotso Kouam Patrick Lagrace**, **Noubouossie Dakin Blair** et **Tahoc Wokam Durrice Léa**.
Cours **GEN1333 — Conception de circuits intégrés** · Université du Québec en Outaouais · Hiver 2026

<p align="center">
  <img src="images/layout_innovus.png" alt="Layout du registre AR après placement et routage dans Innovus" width="520">
  <br><em>Layout du registre après placement et routage (Cadence Innovus)</em>
</p>
---

## English summary

A 4-bit multifunction address register (hold, shift left, synchronous clear, decrement by 3 modulo 16, parallel load) taken from VHDL RTL to physical layout through the full Cadence RTL-to-GDS flow in TSMC 65 nm CMOS.

Flow: functional simulation (NCSim/SimVision) → synthesis with SDC constraints (Genus) → post-synthesis simulation with SDF → place and route (Innovus) → post-layout simulation with real delays.
Results: 22 standard cells, 16.8 µW total power, timing met at 100 MHz with +9.05 ns setup slack after routing; connectivity and geometry checks clean.

Team project (4 students), Integrated Circuit Design (GEN1333), Université du Québec en Outaouais, Winter 2026
---

## Sommaire

- [Le registre AR](#le-registre-ar)
- [Flot de conception](#flot-de-conception)
- [Résultats](#résultats)
- [Simulations](#simulations)
- [Difficultés rencontrées](#difficultés-rencontrées)
- [Contenu du dépôt](#contenu-du-dépôt)
- [Équipe](#équipe)

---

## Le registre AR

Registre synchrone de **4 bits**, cadencé sur le front montant de l'horloge. Trois signaux de contrôle (`m2`, `m1`, `m0`) choisissent l'opération :

<p align="center">
  <img src="images/schema_bloc.png" alt="Schéma bloc du registre multifonction" width="320">
</p>

| m2 | m1 | m0 | Opération |
|:-:|:-:|:-:|---|
| 0 | 0 | 0 | Conservation de l'état (*hold*) |
| 0 | 0 | 1 | Décalage à gauche, avec entrée série |
| 0 | 1 | x | Remise à zéro synchrone (`0000`) |
| 1 | 0 | x | Décrémentation par 3 (modulo 16) |
| 1 | 1 | x | Chargement parallèle de `e[3:0]` |

Le registre est modélisé comme une **machine de Moore à 16 états** et décrit en VHDL synthétisable par un seul processus synchrone : [`rtl/AR_register.vhd`](rtl/AR_register.vhd).

## Flot de conception

```mermaid
flowchart LR
    A["<b>RTL</b><br/>VHDL"] --> B["<b>Simulation<br/>fonctionnelle</b><br/>NCSim"]
    B --> C["<b>Synthèse</b><br/>Genus<br/>+ contraintes SDC"]
    C --> D["<b>Simulation<br/>post-synthèse</b><br/>netlist + SDF"]
    D --> E["<b>Placement<br/>et routage</b><br/>Innovus"]
    E --> F["<b>Simulation<br/>post-placement</b><br/>délais réels"]
```

| Étape | Outil | Ce qui est vérifié |
|---|---|---|
| Simulation fonctionnelle | NCSim / SimVision | Chaque opération du registre, au niveau RTL |
| Synthèse RTL | Cadence Genus | Passage aux cellules standard TSMC 65 nm (`syn_generic` → `syn_map` → `syn_opt`), rapports de surface, puissance et timing |
| Simulation post-synthèse | NCSim + annotation SDF | Comportement de la netlist avec les délais des portes |
| Placement et routage | Cadence Innovus | Floorplan, anneaux et bandes d'alimentation, placement, routage, vérifications de connectivité et de géométrie |
| Simulation post-placement | NCSim + annotation SDF | Comportement avec les délais réels, interconnexions comprises |

## Résultats

**Après synthèse (Genus), horloge de 10 ns (100 MHz)**

| Mesure | Valeur |
|---|---|
| Cellules | **22** (4 séquentielles, 18 combinatoires) |
| Surface (unités Genus) | 162,4 au total : 79,2 pour les cellules + 83,2 pour les interconnexions |
| Puissance totale | 16,8 µW (15,0 dynamique + 1,8 fuite) |
| Slack de setup | **+9,20 ns**, aucune violation |
| Fanout maximal | 5 |

**Après placement et routage (Innovus)**

| Mesure | Valeur |
|---|---|
| Setup | **MET**, slack de +9,05 ns |
| Délai du chemin critique | 0,839 ns |
| Connectivité et géométrie | vérifiées sans erreur |

Le délai du chemin critique augmente légèrement après routage, à cause des interconnexions physiques, mais la marge temporelle reste très large.

## Simulations

**Simulation fonctionnelle (RTL)** : reset, chargement de `1010`, hold, deux décalages à gauche, décrémentation par 3, puis test du dépassement (`0001 − 3 = 1110`).

![Simulation fonctionnelle](images/simulation_fonctionnelle.png)

**Simulation post-synthèse** : même scénario sur la netlist de portes, avec les délais de propagation.

![Simulation post-synthèse](images/simulation_post_synthese.png)

**Simulation post-placement et routage** : délais réels annotés depuis Innovus.

![Simulation post-placement](images/simulation_post_placement_1.png)
![Simulation post-placement (suite)](images/simulation_post_placement_2.png)

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `cannot open source file './tcbn65gplus.v'` | Modèles de simulation des cellules TSMC absents du répertoire | Copie de la bibliothèque depuis le kit CMC |
| Cellules non résolues (`DFQD1`, `AO22D0`…) | Bibliothèque non compilée avant le design | Compilation de `tcbn65gplus.v` avant la netlist |
| `ncsdfc: Command not found` | Environnement Cadence non chargé | `source ~/bin/nc.csh` |
| Échec de `write_hdl` dans Genus | Répertoire de sortie invalide | Relance depuis un dossier de travail valide |
| Script de synthèse généré incomplet | Nom du design et chemins des bibliothèques à définir | Ajustement manuel du script |

Le détail de chaque séance est dans le [journal de bord](docs/Journal%20de%20bord%20de%20projet_Team_1.pdf).

## Contenu du dépôt

| Dossier / fichier | Description |
|---|---|
| [`rtl/AR_register.vhd`](rtl/AR_register.vhd) | Description VHDL synthétisable du registre |
| [`sim/AR_register_tb.vhd`](sim/AR_register_tb.vhd) | Banc d'essai VHDL de la simulation fonctionnelle |
| [`sim/AR_register_tb.v`](sim/AR_register_tb.v) | Banc d'essai Verilog des simulations sur netlist |
| [`sim/post_synthese/`](sim/post_synthese/), [`sim/post_placement/`](sim/post_placement/) | Fichiers de commande d'annotation SDF |
| [`synthese/`](synthese/) | Script Genus (`synth.tcl`), modèle de script complet et contraintes temporelles (`AR_register.sdc`) |
| [`placement_routage/`](placement_routage/) | Historique des commandes Innovus et définition de la vue d'analyse (MMMC) |
| [`docs/`](docs/) | Rapport final (42 pages), journal de bord et présentation |
| [`images/`](images/) | Schéma bloc, chronogrammes et layout |

> **Fichiers non publiés.** La bibliothèque de cellules standard **TSMC 65 nm** (`tcbn65gplus`) est confidentielle et fournie sous licence par CMC Microsystèmes. Elle n'est donc pas incluse, pas plus que les fichiers qui en dérivent directement : netlists mappées, fichiers de délais SDF et base de données Innovus. Les scripts font référence aux chemins du kit CMC.

## Équipe

| Membre |
|---|
| Bekobo Nguedi Ariel Toussaint |
| Fotso Kouam Patrick Lagrace |
| Noubouossie Dakin Blair |
| Tahoc Wokam Durrice Léa |
