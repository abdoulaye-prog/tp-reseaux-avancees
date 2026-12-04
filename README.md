# TP Réseaux avancés

Ce dépôt regroupe trois travaux pratiques réalisés dans le cadre du module **Services Réseaux Avancés** à l’École Supérieure Polytechnique – DGI (L3 GLSI, année universitaire 2026-2027). Les rapports portent sur la mise en place de services d’accès distant sécurisés et de contrôle graphique à distance.

## Rapports

| Rapport | Thèmes principaux | Accès |
|---|---|---|
| [Mise en place du protocole SSH](rapports/01-ssh/rapport.md) | OpenSSH, connexion distante, clés Ed25519, tunnel SSH et Apache | [Ouvrir le rapport](rapports/01-ssh/rapport.md) |
| [Connexion Bureau à distance avec RDP](rapports/02-rdp/rapport.md) | RDP, xrdp, Debian, Windows et VirtualBox | [Ouvrir le rapport](rapports/02-rdp/rapport.md) |
| [Configuration et utilisation de VNC et noVNC](rapports/03-vnc-novnc/rapport.md) | TigerVNC, tunnel SSH, Websockify et accès via navigateur | [Ouvrir le rapport](rapports/03-vnc-novnc/rapport.md) |

## Organisation du dépôt

```text
.
├── README.md
├── rapports/
│   ├── 01-ssh/
│   │   ├── rapport.md
│   │   └── images/
│   ├── 02-rdp/
│   │   ├── rapport.md
│   │   └── images/
│   └── 03-vnc-novnc/
│       ├── rapport.md
│       └── images/
└── sources/
    └── rapports Word originaux (.docx)
```

Les fichiers Markdown sont accompagnés des captures d’écran extraites des documents Word afin de conserver les preuves et les étapes de manipulation. Les documents Word originaux sont également conservés dans `sources/`.

**Auteur :** Abdoulaye Gueye  
**Enseignant :** Dr. GUEYE
