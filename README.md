# Infrastructure réseau d'entreprise multisite sécurisée — Huawei eNSP

**Projet d'intégration Système et Réseau (PI2)** · Licence L3 Réseaux et Services Informatiques · ISET Radès · 2026–2027
**Auteur :** Mohamed Chedi Aloui

Maquette complète d'un réseau d'entreprise sur deux sites (siège et production), avec une ONG hébergée qui dispose de son propre accès Internet. L'environnement associe Huawei eNSP, deux VM Rocky Linux sous VMware et un **vrai PC Windows** raccordé à la simulation. Ce PC joue tour à tour le poste interne, l'internaute et l'employé nomade en VPN.

> Le rapport complet (49 pages) se trouve dans [`docs/Rapport_PI2_Mohamed_Chedi_Aloui.pdf`](docs/Rapport_PI2_Mohamed_Chedi_Aloui.pdf). Ce README le résume. Le rapport et les configurations sauvegardées font foi.

![Topologie réalisée sous Huawei eNSP](evidence/01-architecture/topologie-ensp.png)

*Topologie réelle de la maquette sous Huawei eNSP, en fonctionnement.*

---

## Points forts

| Domaine | Ce qui a été réalisé | Preuve |
|---|---|---|
| **VPN nomade L2TP/IPsec** | Tunnel établi **depuis un vrai PC Windows externe** (192.168.50.10) jusqu'au pare-feu USG (10.0.0.1). IKEv1 avec ESP en mode transport, AES-256 / SHA2-256, puis PPP CHAP. Le PC reçoit l'adresse 172.18.1.26. | [evidence/09-vpn-l2tp-ipsec](evidence/09-vpn-l2tp-ipsec) |
| **Intranet et Samba via le VPN** | Ports TCP 80 et 445 du serveur 172.16.1.70 joints par l'interface `VPN-Entreprise`. Le fichier `Test_VPN.txt` est écrit puis relu dans le partage Direction ; les partages Finance et IT sont refusés. | `06` à `09` dans le même dossier |
| **Segmentation VLAN / VLSM** | 14 VLAN, VLSM dans 172.16.0.0/16 (entreprise) et 172.17.0.0/16 (ONG). Les passerelles sont portées par le pare-feu (sous-interfaces dot1q sur un Eth-Trunk LACP). | [docs/plan-adressage.md](docs/plan-adressage.md) |
| **Wi-Fi centralisé** | Contrôleur AC6005 : **4 AP opérationnels** (*normal*) gérés en CAPWAP, 2 groupes d'AP (SIEGE, ONG), 4 SSID (Direction, IT, Invités, ONG), 4 stations associées. Plafond de 50 invités par profil SSID et pool de 50 baux. | [evidence/03-wifi-centralise](evidence/03-wifi-centralise) |
| **Politique firewall** | Zones trust / dmz / untrust / local, 19 règles plus la règle `default deny`. Isolement explicite trust→trust des invités, des ouvriers et de l'ONG. | [docs/matrice-flux.md](docs/matrice-flux.md) |
| **NAT** | NAT source Easy-IP (PAT) pour le LAN. NAT Server `WEB-PUBLIC` publie 10.0.0.1:80 vers le serveur DMZ 172.16.3.130:80. | [evidence/05-nat-dns](evidence/05-nat-dns) |
| **Accès indépendant de l'ONG** | Routage par politique (PBR) : l'Internet de l'ONG passe par son propre FAI (next-hop 10.0.0.6, Easy-IP sur GE1/0/4). Le service Cloud répond HTTP 200. | [evidence/06-ong](evidence/06-ong) |

---

## Architecture

- **Cœur replié :** le pare-feu **USG6000V** porte la passerelle de chaque VLAN, donc tout flux entre segments passe par la politique de sécurité. Il est relié au commutateur de cœur **SW-CORE** (S5700) par l'agrégation **Eth-Trunk1 en LACP** (GE1/0/2 + GE1/0/3).
- **Siège :** SW-ACC1/2/3 pour les postes et les AP. **Production :** SW-PRODUCTION (VLAN 80 techniciens, VLAN 90 ouvriers, câblé uniquement). **ONG :** SW-ONG (VLAN 70/71/72) et AP4.
- **Deux sorties Internet :** FAI principal `ISP` (WAN 10.0.0.0/30, réseau de l'internaute 192.168.50.0/24, zone d'hébergement DNS 198.51.100.0/24) et FAI de l'ONG `ISP-ONG` (WAN 10.0.0.4/30, Cloud 203.0.113.10).
- **Serveurs :** deux VM Rocky Linux. `SERVEUR-INTRANET` 172.16.1.70 (VLAN 100) héberge Apache, Samba et SSH. `SERVEUR-DMZ` 172.16.3.130 (DMZ publique) héberge Apache et SSH.

![Architecture générale](diagrams/02-architecture-generale.png)

| Schéma | Fichier |
|---|---|
| Topologie réelle sous eNSP | [evidence/01-architecture/topologie-ensp.png](evidence/01-architecture/topologie-ensp.png) |
| Plan logique VLAN / sous-réseau / passerelle | [diagrams/03-plan-logique-vlan.png](diagrams/03-plan-logique-vlan.png) |
| Chemin DHCP filaire et Wi-Fi | [diagrams/04-chemin-dhcp.png](diagrams/04-chemin-dhcp.png) |
| Wi-Fi centralisé (CAPWAP, groupes, SSID) | [diagrams/05-wifi-centralise.png](diagrams/05-wifi-centralise.png) |
| NAT, publication et PBR ONG | [diagrams/06-nat-publication-pbr-ong.png](diagrams/06-nat-publication-pbr-ong.png) |
| Matrice de sécurité | [diagrams/08-matrice-securite.png](diagrams/08-matrice-securite.png) |
| VPN L2TP/IPsec : rôle de chaque couche | [diagrams/10-vpn-l2tp-ipsec-couches.png](diagrams/10-vpn-l2tp-ipsec-couches.png) |

## Technologies

| Catégorie | Éléments |
|---|---|
| Simulation | Huawei eNSP, VMware Workstation (VMnet2, 11, 12), objets Cloud eNSP |
| Équipements | USG6000V (VRP V500R005C10SPC300), AC6005 (V200R007C10SPC300), AP6050DN ×1 / AP7050DE ×3, S5700 ×6, AR2220 ×2 |
| Réseau | 802.1Q, LACP, VLSM, DHCP (SW-CORE et AC), CAPWAP, WPA2-PSK, routage statique, PBR |
| Sécurité | Zones USG, politique de sécurité, NAT Easy-IP, NAT Server, IKEv1/IPsec, L2TP, PPP CHAP |
| Systèmes | Rocky Linux : Apache 2.4.62, OpenSSH, Samba 4.22, firewalld, SELinux |
| Client | Windows 11 (PowerShell 5.1, client VPN natif L2TP/IPsec), Wireshark |

---

## Fonctions démontrées

Chaque ligne renvoie à une preuve : capture d'un essai réel ou relevé CLI. Le détail par fonction est dans [docs/documentation-technique.md](docs/documentation-technique.md).

| Réf. | Fonction | Mise en œuvre | Résultat démontré |
|---|---|---|---|
| E01 | Architecture, LACP | Cœur replié, Eth-Trunk1 LACP | `display eth-trunk 1` : 2 membres *Selected* |
| E02/E03 | Plan d'adressage, affectation | 14 VLAN en VLSM | Sous-interfaces *up/up*, baux relevés |
| E04 | DHCP | SW-CORE (8 pools filaires) + AC (4 pools Wi-Fi) | 8 postes filaires adressés, passerelle 5/5 ; 648 adresses, 0 conflit |
| E05 | Web Intranet et public | Apache sur deux Rocky Linux | Les deux portails servis ; HTTP 200 pour `www.entreprise2026.org` |
| E06 | SSH de mise à jour | Compte `adminweb`, règle `IT-TO-SSH` | Session SSH et page mise à jour à distance |
| E07 | Wi-Fi centralisé | AC6005, CAPWAP, groupes SIEGE/ONG, 4 SSID | `display ap all` : **4 AP *normal*** ; 4 stations associées, une par SSID |
| E08 | Internet simulé, NAT/PAT | Easy-IP + NAT Server `WEB-PUBLIC` | L'internaute 192.168.50.10 atteint le portail public par l'IP et par le nom |
| E09 | DNS chez le FAI | Serveur 198.51.100.10 | `www.entreprise2026.org` résolu en 10.0.0.1 |
| E10 | Politique de sécurité | 3 zones, 19 règles + défaut | Technicien autorisé ; ouvrier, invité et ONG refusés vers l'Intranet |
| E11 | ONG indépendante | PBR vers ISP-ONG, isolement | HTTP 200 du Cloud ONG par la sortie dédiée ; LAN refusé |
| O01 | Stockage Samba | 4 partages par groupe, SMB2 | Direction en lecture/écriture, Finance et IT refusés, Commun consultable |
| O02 | **VPN nomade L2TP/IPsec** | IKEv1, ESP AES-256/SHA2-256, PPP CHAP | **IKE SA *READY*, ESP 15/85 paquets, TCP 80/445 et SMB depuis 172.18.1.26** |

### Réserves

Deux points restent à démontrer :

- **Wi-Fi :** la découverte du contrôleur **par l'option DHCP 43**. Elle est configurée, mais l'adresse de l'AC avait été saisie une fois sur AP1.
- **VPN :** le **test négatif du L2TP non chiffré**. L'ACL 3096 est appliquée sur l'ISP, mais ses 21 correspondances concernent la règle `permit`, pas la règle `deny`.

Les améliorations proposées (DMZ ouverte au LAN, nettoyage des règles de test, zone DNS inverse, haute disponibilité…) sont détaillées dans [docs/ameliorations-et-perspectives.md](docs/ameliorations-et-perspectives.md).

---

## Organisation du dépôt

```
.
├── README.md
├── docs/                 Rapport final PDF, plan d'adressage, matrice des flux, documentation technique, améliorations
├── diagrams/             Schémas explicatifs du rapport (PNG)
├── configs/huawei/       Configurations sauvegardées des 10 équipements eNSP, secrets masqués
├── configs/servers/      Extrait Samba (transcription de testparm)
├── scripts/              Rôle des scripts (aucun script d'automatisation dans la maquette finale)
├── evidence/             Captures classées par fonctionnalité, avec légendes
└── lab/                  Topologie eNSP (.topo), prérequis, versions et procédure de reproduction
```

## Sécurité de la publication

- Toutes les valeurs secrètes des configurations ont été remplacées par `<SECRET-MASQUE>` : clé pré-partagée IKE, phrases WPA2, mots de passe chiffrés ou en clair. Voir [scripts/outils/sanitize_huawei_cfg.py](scripts/outils/sanitize_huawei_cfg.py).
- Les captures publiées ont toutes été relues : aucune clé, aucune phrase Wi-Fi, aucun mot de passe visible. L'empreinte de la clé SSH est masquée.
- Ne sont **pas** publiés : les images système Huawei, les disques des VM, les fichiers `flash.efz` des équipements, l'archive brute des captures et les illustrations non probantes.

## Reproduire la maquette

Voir [lab/README.md](lab/README.md) pour les prérequis, les versions, l'import de la topologie, le rattachement des objets Cloud aux cartes VMware et la restauration des configurations.
