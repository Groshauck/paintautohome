# PaintAutoHome 🎨🤖

AGV autonome avec robot ABB 6 axes pour cartographie 3D et peinture murale - ROS2 + SLAM + Nav2

## 🎯 Objectif du Projet

Développer un système complet permettant à un AGV (Véhicule Autonome Guidé) de :
1. **Cartographier** une pièce en 3D avec LIDAR et caméra RGB-D
2. **Localiser et naviguer** de manière autonome (SLAM + Nav2)
3. **Embarquer un bras robot ABB 6 axes** pour les opérations de peinture
4. **Détecter les surfaces** à peindre (murs, plafonds, etc.)
5. **Exécuter automatiquement** les séquences de peinture

## 📋 Architecture du Système

```
┌─────────────────────────────────────────────────┐
│         Main Controller (Orchestration)          │
└────────────────┬─────────────────────────────────┘
                 │
    ┌────────────┼────────────┬──────────────┐
    ▼            ▼            ▼              ▼
┌─────────┐  ┌─────────┐  ┌──────────┐  ┌──────────┐
│   AGV   │  │ SLAM &  │  │ Vision & │  │ Robot    │
│Hardware │  │ Nav2    │  │ Detection│  │ Arm ABB  │
│         │  │         │  │          │  │          │
│-LIDAR 3D│  │-Map Gen │  │-RealSense│  │-TCP/IP   │
│-RealSense│ │-Nav Path│  │-Wall Det │  │-Traj Gen │
│-IMU/Enc │  │-Localize│  │-Planning │  │-Execution│
│-Bumpers │  │         │  │          │  │          │
└─────────┘  └─────────┘  └──────────┘  └──────────┘
```

## 🔧 Stack Technologique

| Composant | Technologie |
|-----------|----------|
| **OS** | Ubuntu 22.04 LTS |
| **ROS** | ROS2 Humble |
| **Navigation** | Nav2 (Navigation 2) |
| **SLAM** | SLAM Toolbox + Cartographer |
| **LIDAR** | RPLidar S3 ou Velodyne Puck (3D) |
| **Vision** | Intel RealSense D435 (RGB-D) |
| **Robot** | ABB IRB 1200/6700 + RobotStudio |
| **Communication** | TCP/IP, ROS2 Topics |
| **Containerization** | Docker + Docker Compose |

## 📦 Structure du Projet

```
paintautohome/
├── src/
│   ├── agv_hardware/          # Gestion capteurs/moteurs AGV
│   ├── agv_navigation/        # Nav2 + SLAM Toolbox
│   ├── robot_arm/             # Interface bras ABB
│   ├── vision_processing/     # Traitement caméra RealSense
│   └── main_controller/       # Orchestration globale
├── launch/                    # Fichiers de lancement ROS2
├── config/                    # Fichiers de configuration
├── tests/                     # Tests unitaires
├── docs/                      # Documentation
├── Dockerfile                 # Conteneur ROS2
├── docker-compose.yml         # Orchestration
├── requirements.txt           # Dépendances Python
└── README.md                  # Ce fichier
```

## 🚀 Installation Rapide

### Option 1 : Docker (Recommandé)

```bash
# Cloner le repository
git clone https://github.com/Groshauck/paintautohome.git
cd paintautohome

# Démarrer l'environnement ROS2
docker-compose up -d

# Entrer dans le conteneur
docker exec -it paintautohome bash

# Compiler les packages
colcon build
source install/setup.bash
```

### Option 2 : Installation locale

```bash
# Installer ROS2 Humble
curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update && sudo apt install ros-humble-desktop

# Cloner et compiler
git clone https://github.com/Groshauck/paintautohome.git
cd paintautohome
rosdep install --from-paths src --ignore-src -y
colcon build
source install/setup.bash
```

## 📚 Backlog du Projet

### Phase 1 : Foundation (Semaines 1-2)
- [ ] #1 - Initialiser structure ROS2
- [ ] #2 - Package gestion hardware AGV
- [ ] #3 - Intégration capteurs LIDAR + RealSense

### Phase 2 : SLAM & Navigation (Semaines 3-4)
- [ ] #4 - Package navigation + Nav2
- [ ] #5 - SLAM Toolbox et cartographie 3D
- [ ] #6 - Tests localisation autonome

### Phase 3 : Intégration Bras ABB (Semaines 5-6)
- [ ] #7 - Interface TCP/IP robot ABB
- [ ] #8 - Planning trajectoire peinture
- [ ] #9 - Simulation RobotStudio

### Phase 4 : Vision & Détection (Semaines 7-8)
- [ ] #10 - Package traitement vision
- [ ] #11 - Détection murs/surfaces
- [ ] #12 - Calibration AGV + Bras

### Phase 5 : Intégration Complète (Semaines 9-10)
- [ ] #13 - Contrôleur principal
- [ ] #14 - Tests intégration complète
- [ ] #15 - Documentation finale

## 🔌 Configuration Capteurs

### LIDAR 3D
- **Modèle** : RPLidar S3 Pro ou Velodyne Puck
- **Port** : USB/Ethernet
- **Frame Rate** : 10-20 Hz
- **Range** : 25-100m

### Caméra RGB-D
- **Modèle** : Intel RealSense D435
- **Format** : RGB + Depth
- **Frame Rate** : 30 FPS
- **Port** : USB 3.0

### IMU + Encodeurs
- **IMU** : MPU9250 ou BMI160
- **Encodeurs** : Intégrés aux moteurs roues
- **Bumpers** : Contacteurs + Ultrason

## 🤖 Configuration Robot ABB

### Modèle Supporté
- **ABB IRB 1200** (Pick & Place)
- **ABB IRB 6700** (Peinture industrielle)

### Interface
- **Protocole** : TCP/IP + RAPID
- **Port** : 5000-5010
- **Simulation** : RobotStudio

## 📖 Documentation Supplémentaire

- [Setup ROS2 Humble](docs/setup_ros2.md)
- [Configuration Hardware](docs/hardware_setup.md)
- [Architecture Logicielle](docs/software_architecture.md)
- [API Robot ABB](docs/abb_interface.md)
- [Guides d'Utilisation](docs/user_guides.md)

## 🧪 Tests & Validation

```bash
# Compiler les tests
colcon build --packages-select agv_hardware
colcon build --packages-select agv_navigation

# Lancer les tests unitaires
colcon test
```

## 📋 Checklist de Démarrage

- [ ] Cloner le repository
- [ ] Installer Docker ou ROS2 localement
- [ ] Compiler les packages (`colcon build`)
- [ ] Vérifier l'installation avec les tests
- [ ] Consulter la documentation pour chaque package

## 🤝 Contribution

Les contributions sont bienvenues ! N'hésitez pas à :
1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/nom-feature`)
3. Commit vos changements (`git commit -m 'Add feature'`)
4. Push vers la branche (`git push origin feature/nom-feature`)
5. Ouvrir une Pull Request

## 📞 Support & Questions

Pour des questions ou rapporter des bugs, veuillez ouvrir une [GitHub Issue](https://github.com/Groshauck/paintautohome/issues).

## 📄 Licence

MIT License - Voir le fichier LICENSE pour plus de détails.

---

**Status du Projet** : 🟡 En développement (Phase 1)

**Dernière mise à jour** : Décembre 2025

**Mainteneur** : @Groshauck