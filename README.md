# 🔐 Academic Keylogger — Étude de la capture clavier et de l'exfiltration de données

## 📌 Présentation

Ce projet a été réalisé dans un **cadre académique et expérimental** afin d'étudier le fonctionnement des keyloggers et de mieux comprendre les techniques utilisées pour capturer des événements clavier et transmettre des données.

L'objectif principal n'est pas de surveiller des utilisateurs, mais de comprendre, dans un environnement de laboratoire contrôlé, **comment une telle menace peut fonctionner et comment elle peut être détectée et contrée**.

Le projet a été développé en **Python** et s'appuie notamment sur la bibliothèque `pynput` pour l'étude des événements clavier et sur `requests` pour l'étude des communications HTTP.

---

## ⚠️ Avertissement de sécurité et d'utilisation

> **Ce projet est exclusivement destiné à l'apprentissage, à la recherche académique et aux tests dans un environnement contrôlé.**

Un keylogger peut être utilisé à des fins malveillantes pour capturer des informations sensibles telles que des mots de passe, des messages ou des données personnelles.

Il est donc strictement recommandé de :

* ne tester le projet que sur une machine ou une machine virtuelle dont vous avez l'autorisation ;
* ne jamais surveiller une personne à son insu ;
* ne jamais collecter de données personnelles sans consentement ;
* ne jamais utiliser ce projet contre un système tiers ;
* utiliser des données de test fictives pendant les expérimentations.

L'auteur décline toute responsabilité concernant une utilisation abusive ou non autorisée de ce projet.

---

# 🎯 Objectifs du projet

Ce projet poursuit plusieurs objectifs pédagogiques :

1. Comprendre le principe général d'un keylogger.
2. Étudier la capture des événements clavier.
3. Comprendre la gestion des données capturées en mémoire.
4. Étudier le principe d'une communication HTTP POST.
5. Comprendre les risques liés à l'exfiltration de données.
6. Identifier les indicateurs permettant de détecter ce type de comportement.
7. Étudier les mesures permettant de réduire les risques liés aux keyloggers.

---

# 🧠 Qu'est-ce qu'un keylogger ?

Un **keylogger** (ou enregistreur de frappes) est un programme capable d'observer et d'enregistrer les événements associés à l'utilisation du clavier.

Dans le contexte de la cybersécurité, les keyloggers peuvent être utilisés :

* dans des logiciels malveillants ;
* pour voler des identifiants ;
* pour espionner des communications ;
* pour récupérer des informations confidentielles.

Cependant, l'étude de leur fonctionnement présente également un intérêt important pour la **défense informatique**.

Comprendre le fonctionnement d'une menace permet notamment de mieux identifier ses comportements et de mettre en place des mécanismes de détection.

---

# 🏗️ Architecture générale

Le prototype étudié repose conceptuellement sur les composants suivants :

```text
                 MACHINE DE TEST
┌─────────────────────────────────────────┐
│                                         │
│     Événements clavier                  │
│              │                          │
│              ▼                          │
│       Module de capture                 │
│              │                          │
│              ▼                          │
│      Buffer de données                  │
│              │                          │
│              ▼                          │
│       Communication HTTP                │
│                                         │
└──────────────────┬──────────────────────┘
                   │
                   │ Environnement
                   │ de laboratoire
                   ▼
          ┌─────────────────┐
          │ Serveur de test │
          │                 │
          │ Réception HTTP  │
          └─────────────────┘
```

Cette architecture permet d'étudier séparément les différentes étapes du processus.

---

# ⚙️ Technologies utilisées

| Technologie       | Utilisation                        |
| ----------------- | ---------------------------------- |
| Python            | Langage de programmation           |
| `pynput`          | Étude des événements clavier       |
| `requests`        | Étude des communications HTTP      |
| `json`            | Formatage des données              |
| `threading`       | Gestion des opérations périodiques |
| Windows / Linux   | Environnements de laboratoire      |
| Machine virtuelle | Isolation des expérimentations     |

---

# 📁 Structure du projet

```text
python-keylogger/
│
├── keylogger.py
├── keylogger.spec
├── protocole d'elaboration du keylogger.txt
├── README.md
└── requirements.txt
```

### Description des fichiers

#### `keylogger.py`

Contient le prototype Python utilisé pour étudier les différents mécanismes du projet.

#### `requirements.txt`

Contient les dépendances Python nécessaires à l'environnement expérimental.

#### `keylogger.spec`

Fichier de configuration associé au processus de génération de l'application Python.

#### `protocole d'elaboration du keylogger.txt`

Document contenant les différentes étapes suivies pendant la réalisation du projet.

#### `README.md`

Documentation principale du projet.

---

# 🔬 Principe de fonctionnement étudié

Le fonctionnement général étudié peut être résumé en plusieurs étapes.

### 1. Observation des événements clavier

Le programme utilise une bibliothèque Python permettant d'observer les événements générés par le clavier.

### 2. Traitement des événements

Les événements sont interprétés afin de différencier différents types de touches, comme :

* caractères ;
* espace ;
* entrée ;
* tabulation ;
* retour arrière ;
* touches spéciales.

### 3. Stockage temporaire

Les données étudiées sont temporairement conservées en mémoire afin de comprendre le fonctionnement d'un buffer de données.

### 4. Communication réseau

Le projet permet également d'étudier le principe d'une transmission HTTP vers un serveur de laboratoire.

Cette partie permet d'aborder la notion d'**exfiltration de données**, qui constitue un comportement particulièrement important à surveiller en cybersécurité.

---

# 🧪 Environnement expérimental

Les expérimentations doivent être réalisées dans un environnement isolé.

Exemple :

```text
Machine hôte
     │
     ├── Machine virtuelle de test
     │       └── Prototype Python
     │
     └── Serveur de laboratoire
             └── Réception des requêtes de test
```

Il est recommandé d'utiliser :

* une machine virtuelle ;
* des comptes de test ;
* des données fictives ;
* un réseau de laboratoire isolé ;
* aucune information personnelle réelle.

---

# 🛡️ Détection et défense

L'étude d'un keylogger permet également d'aborder plusieurs techniques de défense.

### Surveillance des processus

Un logiciel de sécurité peut rechercher des programmes inconnus ou suspects exécutés sur le système.

### Analyse réseau

Une surveillance des connexions sortantes peut permettre d'identifier des communications inhabituelles.

Par exemple :

```text
Application inconnue
       │
       ▼
Connexion HTTP inhabituelle
       │
       ▼
Serveur externe
```

Ce type de comportement peut constituer un indicateur intéressant lors d'une analyse de sécurité.

### Analyse comportementale

Certains comportements peuvent être surveillés :

* écoute inhabituelle du clavier ;
* processus inconnus exécutés en arrière-plan ;
* communications réseau périodiques ;
* programmes inconnus lancés au démarrage ;
* connexions vers des destinations inhabituelles.

### Mesures de protection

Quelques mesures générales :

* maintenir le système à jour ;
* utiliser une solution de sécurité fiable ;
* limiter les privilèges des applications ;
* surveiller les programmes exécutés ;
* contrôler les connexions réseau sortantes ;
* éviter l'installation de logiciels provenant de sources inconnues.

---

# 📊 Résultats attendus

À travers ce projet, l'étudiant doit être capable de :

* expliquer le fonctionnement général d'un keylogger ;
* identifier les différentes étapes d'une capture clavier ;
* comprendre le principe d'une exfiltration de données ;
* analyser une communication HTTP ;
* identifier certains indicateurs de compromission ;
* proposer des mécanismes de détection ;
* proposer des mesures de protection.

---

# 🎓 Contexte académique

Ce projet s'inscrit dans le cadre de l'apprentissage de la **cybersécurité**, de la **programmation Python** et de l'analyse des techniques utilisées par certaines menaces informatiques.

L'approche adoptée est volontairement orientée vers la compréhension et la défense :

> **Comprendre une technique offensive afin de mieux savoir comment la détecter et s'en protéger.**

---

# 📚 Ressources

* Documentation Python : https://docs.python.org/
* Documentation `pynput` : https://pynput.readthedocs.io/
* Documentation Requests : https://requests.readthedocs.io/

---

# ⚖️ Licence et utilisation responsable

Ce projet est publié à des fins **éducatives et académiques**.

Toute expérimentation doit être effectuée uniquement sur des systèmes dont l'utilisateur possède l'autorisation.

L'utilisation de techniques de capture de frappes sur le système d'une autre personne sans son consentement peut constituer une atteinte à la vie privée et être illégale.

---

## 👨‍💻 Auteur

**Projet académique — Cybersécurité**

Développé dans le cadre d'une étude sur :

* la capture des événements clavier ;
* l'exfiltration de données ;
* l'analyse comportementale ;
* la détection des menaces ;
* la sécurité des systèmes informatiques.
