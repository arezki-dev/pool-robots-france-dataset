# Dataset Robots Piscine Autonomes France 2026

Comparatif complet des **robots piscine autonomes** disponibles en France : prix, autonomie, surface couverte, fonctionnalites.

Source et guide complet : **[robot-piscine.org](https://www.robot-piscine.org)**

## Donnees incluses

| Colonne | Description |
|---|---|
| Marque | Fabricant (AIPER, WYBOT, Dolphin, Zodiac, TALOSBO) |
| Modele | Reference du produit |
| Type | Sans fil / Filaire |
| Prix_EUR | Prix indicatif Amazon.fr |
| Autonomie_h | Duree batterie (heures) |
| Surface_m2 | Surface piscine maximale (m2) |
| Fond | Nettoie le fond |
| Parois | Nettoie les parois |
| Ligne_eau | Nettoie la ligne d'eau |
| Wifi | Application mobile |
| Batterie | Batterie remplacable |
| Poids_kg | Poids (kg) |
| ASIN | Identifiant Amazon |
| Note_avg | Note moyenne Amazon |
| Nb_avis | Nombre d'avis Amazon |
| Annee | Annee de lancement |

## Robots inclus

- **AIPER** : Seagull Pro, Seagull Plus, Seagull SE
- **WYBOT** : S3, Osprey 700, S1 Pro
- **TALOSBO** : X5 Pro, X3
- **Dolphin** : S200, S300, E30
- **Zodiac** : Tornax OT2020, CNX 20 iQ

## Utilisation

```python
import pandas as pd
df = pd.read_csv('robots_piscine.csv', sep=';')
print(df[df['Prix_EUR'] < 400].sort_values('Note_avg', ascending=False))
```

## Source et methodologie

Donnees collectees depuis Amazon.fr et les sites officiels des marques.
Guide d'achat complet : [https://www.robot-piscine.org/quel-robot-piscine-choisir/](https://www.robot-piscine.org/quel-robot-piscine-choisir/)

Comparatifs detailles :
- [Meilleur robot piscine sans fil 2026](https://www.robot-piscine.org/meilleur-robot-piscine-sans-fil/)
- [AIPER vs Dolphin comparatif](https://www.robot-piscine.org/aiper-vs-dolphin-comparatif/)
- [AIPER vs WYBOT vs TALOSBO](https://www.robot-piscine.org/aiper-vs-wybot-talosbo-comparatif/)
- [Dolphin vs Zodiac](https://www.robot-piscine.org/dolphin-vs-zodiac-comparatif/)

## Licence

CC0 1.0 Universal — donnees libres de droits.
