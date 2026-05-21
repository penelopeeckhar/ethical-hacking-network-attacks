# 🔐 Ethical Hacking — Network Attacks & Security Audit

> Travaux Pratiques réalisés dans le cadre du module **Ethical Hacking**  
> École Nationale des Sciences Appliquées — Fès (ENSA Fès)  
> Filière : **GDNC2** | Année universitaire : **2025/2026**  
> Encadrante : **Pr. Meryem Cherkaoui Semmouni**  
> Réalisé par : **Abir Majdi**

---

## 📁 Structure du Repository

```
ethical-hacking-network-attacks/
│
├── TP1-Attaques-Reseau/
│   ├── enonce/
│   │   └── TP1_Enonce_Prof.pdf
│   └── reponse/
│       └── ABIR MAJDI TP1.pdf
│
└── TP2-Audit-Securite/
    ├── enonce/
    │   └── TP2_Enonce_Prof.pdf
    └── reponse/
        └── ABIR MAJDI TP2 Audit de Sécurité d'un Système Informatique.pdf
```

---

## 📚 Contenu des TPs

### TP1 — Attaques Réseau

**Objectif :** Étudier et reproduire les attaques réseau classiques dans un environnement virtualisé isolé.

**Environnement de travail :**
- 🖥️ Machine attaquante : **Kali Linux**
- 🎯 Machine cible : **Metasploitable 2**

**Thèmes abordés :**
- Capture et analyse de trafic avec **Wireshark**
- **ARP Spoofing** — empoisonnement de table ARP
- **Man-in-the-Middle (MitM)** — interception de credentials en clair
- **DNS Spoofing** — falsification de réponses DNS

**Protocoles étudiés :** ARP, DNS, HTTP, FTP, Telnet

---

### TP2 — Audit de Sécurité d'un Système Informatique

**Objectif :** Réaliser un audit complet d'une infrastructure réseau en utilisant les outils fondamentaux de sécurité.

**Environnement de travail :**
- 🖥️ Machine auditrice : **Kali Linux**
- 🎯 Machine cible : **Metasploitable 2**

**Thèmes abordés :**
- **Netcat** — communications réseau, transfert de fichiers, backdoor
- **Nmap** — scan de ports, détection de services et de vulnérabilités
- Analyse de l'exposition d'un système aux menaces

---

## 🛠️ Outils Utilisés

| Outil | Utilisation |
|-------|-------------|
| Wireshark | Analyse de trafic réseau |
| Nmap | Scan réseau et audit de sécurité |
| Netcat | Communication réseau bas niveau |
| arpspoof / ettercap | ARP Spoofing & MitM |
| dnsspoof | DNS Spoofing |
| Kali Linux | Système d'exploitation de l'attaquant |
| Metasploitable 2 | Cible vulnérable intentionnellement |

---

## ⚠️ Avertissement Éthique

> Toutes les manipulations présentées dans ces TPs sont réalisées dans un **environnement virtualisé isolé**, à des fins **strictement pédagogiques**.  
> Reproduire ces techniques sur des systèmes réels sans autorisation explicite est **illégal**.  
> Ces travaux respectent le cadre légal et éthique de l'Ethical Hacking.
