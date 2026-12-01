# Régulation eau du tube laser CO2 (150 W crête / 130 W continu)

Régulation à 22 °C d'un bain tampon de 30 L refroidissant le tube laser, avec
interverrouillage de sécurité sur l'alimentation MYJG (le laser ne peut tirer
que si le refroidissement est opérationnel). Carte : ESP32-WROOM-32.

## Contenu

| Fichier | Rôle |
|---|---|
| [projet_regulation_laser.md](projet_regulation_laser.md) | Journal et description complète du projet |
| [firmware/laser_bain_regulation/](firmware/laser_bain_regulation/) | Firmware PlatformIO (copier `src/secrets.h.example` en `src/secrets.h`) |
| [revue_firmware_2026-11-25.md](revue_firmware_2026-11-25.md) | Revue du firmware du 2026-11-25 |
| [inventaire_composants.md](inventaire_composants.md) | Inventaire des composants |
| [nomenclature_regulation_laser.html](nomenclature_regulation_laser.html) / [.pdf](nomenclature_regulation_laser.pdf) | Nomenclature |
| [pcb/](pcb/) | Projet EasyEDA Pro (schémas + 3 PCB) et Gerber commandés le 2026-11-24 |
| [fiche_releves_essais_eau.html](fiche_releves_essais_eau.html) / [.pdf](fiche_releves_essais_eau.pdf) | Fiche de relevés des essais en eau |

Historique repris du dépôt [oeil-atelier-mcp](https://github.com/SierraCharlie56/oeil-atelier-mcp), où le projet a démarré.
