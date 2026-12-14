# Bonjour, je suis Habirou BANI 👋

**Futur administrateur systèmes, réseaux et cybersécurité** — en dernière année de Bachelor (Bac+3, RNCP niveau 6) à l'**IMIE Paris**.

🔎 **Je recherche** un **stage de fin d'études** (3 à 6 mois, dès février 2027) puis une **alternance** pour la rentrée 2027,  
en **administration systèmes & réseaux, infrastructure, support** ou **cybersécurité (SOC N1)**.

---

## 🧭 Mon parcours

- 🎓 **Bachelor Administrateur systèmes, réseaux et cybersécurité** — IMIE Paris *(en cours)*
- 🎓 **Licence professionnelle Informatique, réseaux et télécoms**
- 💼 **Analyste technique** — QOTTO Bénin *(aujourd'hui Izili Bénin, groupe Izili)*

## 🛠️ Compétences

| Domaine | Outils et notions |
|---|---|
| **Réseaux** | Cisco IOS, Packet Tracer, VLAN, routage (RIP, OSPF), IPsec, adressage IPv4 |
| **Systèmes** | Windows, Linux, virtualisation (VMware, Proxmox VE) |
| **SOC / détection** | SIEM Elastic (Kibana, Fleet), KQL, règles de détection, MITRE ATT&CK, journaux Windows / Linux |
| **Cybersécurité** | Kali Linux, Nmap, Metasploitable, TryHackMe |
| **Outils** | Git / GitHub |

---

## 📂 Mes projets

### 🏢 AFRIVEST GROUP — architecture et sécurisation d'un SI multi-sites *(projet fil rouge, en cours)*
Conception complète du SI d'un groupe de 450 personnes sur 3 sites (Abidjan, Dakar, Douala) après une attaque par ransomware.
- **Segmentation** en 10 zones, **DMZ** entre deux paires de pare-feu de marques différentes, reverse proxy + WAF
- **Interconnexion IPsec IKEv2** avec 2 chemins indépendants par filiale, **OSPF** multi-zones, filtrage en refus par défaut
- **Sauvegarde 3-2-1-1-0** anti-ransomware, bastion d'administration + MFA, SIEM, RODC en filiale
- Maquette de labo sous PNETLab (VyOS, Open vSwitch, Debian) *en cours de test*

➡️ *[Voir la présentation](https://github.com/habirou-bani/afrivest-architecture-si)*

### 🛡️ SIEM Elastic — détection et investigation d'intrusion
Déploiement d'un SIEM **Elastic** (Elastic Cloud, Kibana, agents Fleet) sur un poste Windows 11 et un serveur Ubuntu.
- **Règles de détection** en KQL (requête et seuil), mappées sur **MITRE ATT&CK**, avec réglage d'un faux positif
- **Investigation** d'une intrusion simulée à partir des seuls journaux : brute force SSH, comptes créés, persistance (cron, service Windows), effacement des journaux
- **Fiche d'incident** : chronologie, IoC, plan de réponse

➡️ *[Voir le dépôt](https://github.com/habirou-bani/siem-elastic)*

### 🔐 Home lab de cybersécurité
Lab personnel monté de A à Z pour m'entraîner à l'attaque et à la défense dans un environnement isolé.
- **Matériel** : mini-PC Dell OptiPlex 5070 Micro (32 Go RAM) dédié à **Proxmox VE**, piloté depuis mon PC portable
- **Réseau** : réseau virtuel **isolé** sous Proxmox, séparé du réseau domestique
- **VM** : **Kali Linux** (attaquant) et **Metasploitable 2** (cible)
- **Réalisé** : reconnaissance avec **Nmap**, première exploitation avec accès root sur la cible
- **Prochaine étape** : architecture segmentée avec pare-feu (zone d'attaque, zone cibles, zone serveurs/défense)

➡️ *[Voir le dépôt](https://github.com/habirou-bani/home-lab)*

### 🌐 TP réseaux Cisco
4 travaux pratiques sous Packet Tracer, chacun documenté (topologie, plan d'adressage, configurations expliquées, vérifications) :
- **DHCP** sur routeur et **routage statique** entre 2 sites
- **Routage statique** entre 3 routeurs en triangle
- **Routage dynamique RIP** sur la même topologie, comparé au statique
- **RIPv2** entre 4 routeurs en anneau, avec redondance

➡️ *[Voir le dépôt](https://github.com/habirou-bani/tp-reseaux-cisco)*

### 🎯 TryHackMe
Entraînement régulier en cybersécurité (parcours **Pre Security** en cours), avec un carnet de notes par room.

---

## 📈 Statistiques GitHub

![Stats](https://github-readme-stats.vercel.app/api?username=habirou-bani&show_icons=true&theme=tokyonight&locale=fr)

## 📫 Me contacter

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/habirou-bani-gani-931b94242)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:habiroub@gmail.com)
