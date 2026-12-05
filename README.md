<div align="center">

# 🏭 Projet Festo — SAÉ PJ8

**Automatisation d'un bras de transfert et d'un poste de distribution / convoyeur Festo**
Pilotage par automates Siemens · Supervision WinCC RunTime · Mise en œuvre du GEMMA

![TIA Portal](https://img.shields.io/badge/TIA%20Portal-V17-009999?style=for-the-badge&logo=siemens&logoColor=white)
![Siemens](https://img.shields.io/badge/ET%20200S%20CPU%20%2B%20S7--1200-Siemens-009999?style=for-the-badge)
![Profinet](https://img.shields.io/badge/R%C3%A9seau-PROFINET-0066B3?style=for-the-badge)
![BUT GEII](https://img.shields.io/badge/BUT%20GEII-IUT%20Annecy-E30613?style=for-the-badge)

<img src="Images/Festo.jpeg" alt="Maquette Festo" width="650">

</div>

---

## 📑 Sommaire

- [Présentation](#-présentation)
- [Objectifs](#-objectifs)
- [Architecture matérielle](#-architecture-matérielle)
- [Architecture réseau](#-architecture-réseau)
- [Entrées / sorties](#-entrées--sorties)
- [Avancement](#-avancement)
- [Documentation (wiki)](#-documentation-wiki)
- [Organisation du dépôt](#-organisation-du-dépôt)
- [Ouvrir le projet](#-ouvrir-le-projet)
- [Auteurs](#-auteurs)

---

## 🎯 Présentation

La partie opérative associe deux stations Festo :

- un **poste de distribution** : un magasin de pièces avec un éjecteur pneumatique, suivi d'un **convoyeur** équipé d'un bloqueur ;
- un **bras de transfert** : un manipulateur pneumatique (gauche / droite, haut / bas) avec une pince, qui déplace les pièces.

La partie opérative est commandée par un **ET 200S CPU**. Un **S7-1200** gère le pupitre opérateur (boutons-poussoirs et voyants) et le panel **KTP700 Basic**. Le pilotage et la supervision se font depuis un **Panel PC** sous **WinCC RunTime**.

## ✅ Objectifs

| # | Objectif | Contenu |
|:-:|---|---|
| 1 | **Configuration** | Configuration matérielle des API, adressage IP, configuration du superviseur, table des E/S |
| 2 | **Mode manuel** | Équations logiques, bloc fonction (FB), interface de pilotage manuel |
| 3 | **Mode automatique** | GRAFCET fonctionnel (SFC), interface de supervision du cycle |
| 4 | **GEMMA** | GRAFCET de conduite (« chef d'orchestre »), FB GEMMA, intégration dans la supervision |

> 📄 Sujet complet : [`Documents/Sujet SAe Festo.pdf`](Documents/Sujet%20SAe%20Festo.pdf)

---

## 🧰 Architecture matérielle

| | Équipement | Rôle |
|:-:|---|---|
| <img src="Images/ET200S%20illustration%20.png" width="110"> | **Siemens ET 200S CPU** | Automate de la partie opérative : lit les capteurs, commande les distributeurs et le convoyeur |
| <img src="Images/S7-1200%20illustration.png" width="110"> | **Siemens S7-1200** | Automate de supervision : lit les boutons du pupitre et commande les voyants |
| <img src="Images/KTP700%20Basic%20illustration%20.png" width="110"> | **KTP700 Basic** | Pupitre tactile constructeur |
| <img src="Images/Panel%20PC%20illustration.png" width="110"> | **Panel PC (WinCC RunTime)** | Poste de pilotage et de supervision |
| <img src="Images/Festo%20illustration%20.png" width="110"> | **Maquette Festo** | Partie opérative : magasin, éjecteur, convoyeur, bras de transfert |

<div align="center">
<img src="Images/Interface%20de%20supervision%20illustration.png" alt="Interface de supervision" width="600">
<br><em>Interface de supervision</em>
</div>

---

## 🌐 Architecture réseau

Les deux automates échangent leurs données dans les deux sens grâce aux **fonctions de communication S7** : le S7-1200 envoie les commandes du pupitre à l'ET 200S, et l'ET 200S lui renvoie l'état de la partie opérative pour allumer les voyants.

```mermaid
flowchart LR
    PC["🖥️ Panel PC<br/>WinCC RunTime"]
    SW(("Switch<br/>PROFINET"))
    ET["ET 200S CPU<br/>(partie opérative)"]
    S7["S7-1200<br/>(supervision)"]
    KTP["KTP700 Basic"]
    PUP["Pupitre opérateur<br/>boutons + voyants"]
    FESTO["⚙️ Maquette Festo<br/>magasin · convoyeur · bras"]

    PC --- SW
    SW --- ET
    SW --- S7
    SW --- KTP
    ET <-->|"Communication S7"| S7
    ET -->|"E/S TOR"| FESTO
    S7 -->|"E/S TOR"| PUP
```

<div align="center">
<img src="Images/Configuration_r%C3%A9seau/Copie%20de%20Profinet.jpeg" alt="Réseau Profinet" width="550">
</div>

---

## 🔌 Entrées / sorties

<details>
<summary><b>Entrées de l'ET 200S (13)</b></summary>

| Variable | Adresse | Description |
|---|:-:|---|
| `I_presence_Piece_Pince` | `%I1.0` | Pièce présente dans la pince |
| `I_bras_gauche` | `%I1.1` | Bras en position gauche |
| `I_bras_bas` | `%I1.2` | Bras en position basse |
| `I_bras_Haut` | `%I1.3` | Bras en position haute |
| `I_Barrière_optique` | `%I1.4` | Barrière optique |
| `I_Presence_Piece_sous_bras` | `%I2.2` | Pièce présente sous le bras |
| `I_bras_droite` | `%I2.3` | Bras en position droite |
| `I_Entree_convoyeur` | `%I3.0` | Pièce en entrée du convoyeur |
| `I_Presence_piece_bloqueur` | `%I3.1` | Pièce au bloqueur |
| `I_Sortie_convoyeur` | `%I3.2` | Pièce en sortie du convoyeur |
| `I_ejecteur_rentree` | `%I4.1` | Éjecteur rentré |
| `I_Absence_piece_mag` | `%I4.2` | Magasin vide |
| `I_Ejecteur_sortie` | `%I4.3` | Éjecteur sorti |

</details>

<details>
<summary><b>Sorties de l'ET 200S (9)</b></summary>

| Variable | Adresse | Description |
|---|:-:|---|
| `Q_Activer/desactiver_barriere_…` | `%Q6.0` | Barrière optique |
| `Q_Bras_Descendre` | `%Q6.1` | Descente du bras |
| `Q_bras_droite` | `%Q6.2` | Déplacement à droite |
| `Q_bras_gauche` | `%Q6.3` | Déplacement à gauche |
| `Q_Pince_ouvrir` | `%Q7.0` | Ouverture de la pince |
| `Q_Tapis_avancer` | `%Q8.0` | Convoyeur marche avant |
| `Q_Bloqueur_Convoyeur` | `%Q8.1` | Bloqueur du convoyeur |
| `Q_Tapis_marcheArrière` | `%Q8.2` | Convoyeur marche arrière |
| `Q_Ejecteur_Magasin` | `%Q8.3` | Éjecteur du magasin |

</details>

> Tableau source : [`Documents/Table des entrées  sorties.md`](Documents/Table%20des%20entr%C3%A9es%20%20sorties.md)

---

## 📈 Avancement

- [x] Relevé des références et configuration matérielle des automates
- [x] Adressage IP et connexion aux équipements
- [x] Table des variables d'E/S
- [x] Mode manuel de test des actionneurs (Panel PC)
- [x] Diagnostic de panne sur l'éjecteur du magasin
- [ ] Communication S7 entre l'ET 200S et le S7-1200
- [ ] Mode manuel complet (FB + interface)
- [ ] Mode automatique (GRAFCET / SFC)
- [ ] GEMMA (GRAFCET de conduite + FB)
- [ ] Supervision complète et essais finaux

---

## 📚 Documentation (wiki)

Le détail de chaque étape se trouve dans le **[wiki du projet](https://github.com/ayssarmah/Projet-Festo/wiki)** :

| Page | Contenu |
|---|---|
| 🔧 [Configuration initiale et tests des actionneurs](https://github.com/ayssarmah/Projet-Festo/wiki/Configuration-initiale-et-tests-des-actionneurs) | Configuration matérielle, recherche des IP par adresse MAC, interfaces, premiers essais |
| 🌐 [Configuration réseau](https://github.com/ayssarmah/Projet-Festo/wiki/Configuration-r%C3%A9seau) | Échange de données entre les deux automates par communication S7 |
| 🛠️ [Maintenance](https://github.com/ayssarmah/Projet-Festo/wiki/Maintenance) | Diagnostic de l'éjecteur : sortie API → électrovanne → vérin |

---

## 🗂️ Organisation du dépôt

```text
Projet-Festo/
├── Documents/
│   ├── Sujet SAe Festo.pdf           # Énoncé de la SAÉ
│   └── Table des entrées  sorties.md # Table des E/S
├── Images/                           # Photos et illustrations (utilisées dans le README et le wiki)
│   ├── Configuration initiale et tests des actionneurs/
│   ├── Configuration_réseau/
│   └── Maintenance/
├── TIA-Portal/
│   └── Projet SAe Festo.ap17         # Projet TIA Portal V17
└── README.md
```

## 🚀 Ouvrir le projet

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/ayssarmah/Projet-Festo.git
   ```
2. Ouvrir `TIA-Portal/Projet SAe Festo.ap17` avec **TIA Portal V17** (ou une version plus récente, qui proposera de mettre le projet à niveau).
3. Régler l'interface PG/PC sur la carte réseau reliée au réseau PROFINET de la salle, puis passer **en ligne**.

---

## 👥 Auteurs

| | |
|---|---|
| **Ayssar Mahjoub** | [@ayssarmah](https://github.com/ayssarmah) |
| **Baptiste Saulet Moës** | [LinkedIn](https://www.linkedin.com/in/baptiste-saulet-mo%C3%ABs-b90a08435/) |

<div align="center">
<sub>Projet réalisé dans le cadre du <b>BUT Génie Électrique et Informatique Industrielle (GEII)</b>, parcours Automatisme et Informatique Industrielle (AII) — IUT d'Annecy, Université Savoie Mont Blanc · 2026-2027</sub>
</div>
