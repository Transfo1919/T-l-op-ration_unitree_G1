<div align="center">
  <h1 align="center">Téléopération Unitree G1 — Projet perso</h1>
  <p align="center">
    Basé sur <a href="https://github.com/unitreerobotics/xr_teleoperate">xr_teleoperate</a> (Unitree Robotics)
  </p>
</div>

## 📖 Description

Téléopération d'un **Unitree G1 EDU** équipé de mains **RH56E2** avec un **Meta Quest 3** pour le suivi des mains, et la caméra **Intel RealSense D435i** intégrée pour le retour vidéo.

Ce dépôt est un fork/dérivé de [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) adapté à notre matériel et documentant les problèmes réellement rencontrés lors de la mise en place — voir la section [Difficultés & solutions](#-difficultés--solutions-rencontrées) ci-dessous, essentielle pour quiconque reprend ce projet.

## 🛠️ Notre matériel

| Élément | Modèle |
|---|---|
| Robot | Unitree G1 EDU |
| Mains | RH56E2 |
| Casque XR | Meta Quest 3 |
| Caméra | Intel RealSense D435i (embarquée) |

## ✋ Mains Inspire RH56E2

Les mains sont pilotées via un driver C++ dédié, **indispensable** : sans lui, aucune commande Python n'atteint les mains.

**Architecture**
```
Python (PC/Jetson) → topic DDS "rt/inspire/cmd" → driver C++ "inspire_g1" (OBLIGATOIRE) → RS485 → mains
```
- Main droite : `/dev/ttyTHS3` — IP `192.168.123.211:6000`
- Main gauche : `/dev/ttyTHS4` — IP `192.168.123.210:6000`
- 12 moteurs au total (6 par main) : auriculaire, annulaire, majeur, index, pouce (flexion), pouce (rotation)

![Architecture mains RH56E2](./RH56E2_Intro.drawio.png)

**Driver `inspire_g1`**
```bash
# Compilation (une seule fois)
git clone github.com/unitreerobotics/dfx_inspire_service && mkdir build && cd build
cmake .. && make -j6

# Lancement (à chaque démarrage)
sudo ./inspire_g1

# Vérifier qu'il tourne
ps aux | grep inspire
```

**Dépannage courant**

| Symptôme | Cause probable | Solution |
|---|---|---|
| Aucune réponse Modbus | `inspire_g1` non lancé | `sudo ./inspire_g1` |
| No response received | Mauvais `slave_id` / port RS485 | Tester `slave_id` 1,2,3 + `ttyTHS3`/`ttyTHS4` |
| Doigts rigides au démarrage | Mode par défaut (normal) | Envoyer `POS_SET [0,0,0,0,0,0]` |
| DDS bloque / timeout | Driver non actif | `ps aux \| grep inspire` |

## ⚠️ Difficultés & solutions rencontrées

> Cette section est le cœur du repo pour la suite du projet — à compléter à chaque nouvelle session.

### Connexion Quest 3 ↔ PC : plusieurs méthodes testées

| Méthode | Résultat | Détail |
|---|---|---|
| USB + `adb reverse` (Quest → adb → Windows → WSL) | ❌ Instable | Trop de couches intermédiaires ; le tunnel `adb reverse` se coupe si le câble bouge ou si le casque se met en veille |
| Wi-Fi direct (même réseau Wi-Fi, connexion via `https://<IP_PC>:8012`) | ❌ Ne fonctionne pas de façon fiable | À documenter : latence / coupures / raison exacte à préciser |
| **Câble Ethernet (PC ↔ Quest 3 ou routeur dédié)** | ✅ **Solution retenue** | Connexion stable, plus de coupures de tunnel |

> 📝 **À compléter** : détail exact du câblage Ethernet (adaptateur USB-C utilisé côté Quest ? passage par un routeur/switch dédié ? IP fixe configurée où ?) — remplace ce paragraphe par la procédure précise pour que la prochaine personne puisse reproduire le setup sans deviner.

### [Espace pour les prochaines difficultés]

- **Problème** :
- **Cause** :
- **Solution** :

## 📦 Installation de base

Environnement testé sur Ubuntu (via WSL / natif — préciser lequel selon votre config finale).

```bash
# Créer l'environnement conda
conda create -n tv python=3.10 pinocchio=3.1.0 numpy=1.26.4 -c conda-forge
conda activate tv

# Cloner ce dépôt
git clone https://github.com/Transfo1919/T-l-op-ration_unitree_G1.git
cd T-l-op-ration_unitree_G1
git submodule update --init --depth 1

# Installer les sous-modules
cd teleop/teleimager && pip install -e . --no-deps && cd ../..
cd teleop/televuer && pip install -e . && cd ../..
```

Pour la configuration SSL/certificats (nécessaire pour la connexion HTTPS du Quest 3) et l'installation du SDK Unitree, voir la [doc officielle xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) — non reproduite ici pour éviter la duplication, cette partie n'a pas posé de problème particulier chez nous.

## 🚀 Lancement

> ⚠️ Toujours garder une distance de sécurité avec le robot.

À compléter avec la commande exacte de lancement utilisée pour votre setup (`teleop_hand_and_arm.py` + arguments).

## 🙏 Remerciements

Ce projet s'appuie sur [xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate) par Unitree Robotics.
