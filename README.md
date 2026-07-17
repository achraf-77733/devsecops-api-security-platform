# DevSecOps API Security Showcase

## 📌 Présentation du projet

Ce dépôt présente l’infrastructure DevSecOps développée dans le cadre de mon projet de fin d’études d’ingénieur.

L’objectif du projet est de sécuriser l’ensemble du cycle de vie d’une API REST en intégrant des mécanismes de sécurité automatisés dans une chaîne DevSecOps complète.

La solution proposée combine :

- L’automatisation CI/CD ;
- Les analyses de sécurité statiques et dynamiques ;
- La conteneurisation ;
- Le déploiement GitOps ;
- L’orchestration avec Kubernetes ;
- Les tests de pénétration des API ;
- La génération de rapports de sécurité.

---

# 🎯 Objectifs

Les principaux objectifs du projet sont :

- Concevoir et développer une API REST sécurisée ;
- Automatiser le processus d’intégration et de déploiement continus ;
- Intégrer des mécanismes de sécurité dans la chaîne CI/CD ;
- Déployer l’application sur Kubernetes via une approche GitOps ;
- Développer un moteur de pentest dédié aux API REST ;
- Générer automatiquement des rapports de sécurité détaillés.

---

# 🏗️ Architecture globale

La solution repose sur plusieurs composants :

- API REST développée avec Spring Boot ;
- Pipeline CI/CD avec GitHub Actions ;
- Analyse statique du code avec SonarQube (SAST) ;
- Analyse des dépendances et des images avec Trivy (SCA) ;
- Conteneurisation avec Docker ;
- Déploiement sur Kubernetes ;
- Déploiement GitOps avec ArgoCD ;
- Tests dynamiques avec OWASP ZAP (DAST) ;
- Moteur de pentest automatisé.

Les différentes architectures sont disponibles dans le dossier `architecture/`.

---

# 🔄 Workflow DevSecOps

```text
Développeur
     ↓
Dépôt GitHub
     ↓
GitHub Actions
     ↓
Build & Tests unitaires
     ↓
Analyse SCA (Trivy)
     ↓
Analyse SAST (SonarQube)
     ↓
Construction de l’image Docker
     ↓
Déploiement Kubernetes
     ↓
Analyse DAST (OWASP ZAP)
     ↓
Moteur de pentest automatisé
     ↓
Rapports de sécurité
```

---

# 🛠️ Technologies utilisées

## Développement

- Java
- Spring Boot
- Maven

## CI/CD

- GitHub Actions

## Sécurité

- SonarQube
- Trivy
- OWASP ZAP

## Conteneurisation

- Docker

## Orchestration

- Kubernetes
- ArgoCD

## Tests

- Postman

---

# 📁 Structure du dépôt

```text
DEVSECOPS-PROJECT-SHOWCASE/

├── architecture/
├── dockerfiles/
├── kubernetes/
├── sample-workflows/
├── screenshots/
└── README.md
```

---

# 📸 Captures d’écran

Le dossier `screenshots/` contient différentes captures illustrant :

- L’exécution du pipeline GitHub Actions ;
- Les analyses SonarQube ;
- Les scans Trivy ;
- Le déploiement Kubernetes ;
- La synchronisation ArgoCD ;
- Les rapports OWASP ZAP ;
- Les rapports générés par le moteur de pentest.

---

# 🔐 Fonctionnalités de sécurité

Le projet intègre plusieurs mécanismes de sécurité :

- Authentification basée sur JWT ;
- Contrôle d’accès basé sur les rôles (RBAC) ;
- Analyse statique du code (SAST) ;
- Analyse des dépendances (SCA) ;
- Analyse dynamique (DAST) ;
- Scan des images Docker ;
- Tests de pénétration automatisés des API.

---

# ⚠️ Remarque importante

Ce dépôt a pour objectif de présenter l’infrastructure DevSecOps ainsi que les mécanismes d’automatisation et de sécurité mis en place durant le projet.

Le code métier de l’application, les fichiers sensibles, les secrets et les configurations internes ne sont volontairement pas inclus.

---

# 🚀 Perspectives

Plusieurs améliorations pourront être envisagées :

- Mise en place du monitoring et de l’observabilité ;
- Intégration de Prometheus et Grafana ;
- Ajout de nouveaux modules de pentest ;
- Support des API GraphQL et gRPC ;
- Intégration de mécanismes d’intelligence artificielle pour l’analyse de sécurité.

---

# 👨‍💻 Auteur

**Achraf Bouaouich**

Ingénieur en informatique

Spécialisation : DevSecOps, Cloud et Cybersécurité

- LinkedIn : votre profil LinkedIn
- GitHub : votre profil GitHub
