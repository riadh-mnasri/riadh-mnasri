<div align="center">

🇫🇷 **Français** · [🇬🇧 English](README.en.md)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=6DB33F&center=true&vCenter=true&width=700&lines=Senior+Tech+Lead+%26+Architect+Java;20%2B+ans+d'exp%C3%A9rience;Spring+Boot+%C2%B7+Kotlin+%C2%B7+Microservices;AI+%26+Cloud+%7C+Claude+%C2%B7+AWS+%C2%B7+Azure+%C2%B7+GCP;Open+to+missions+%F0%9F%9F%A2)](https://linkedin.com/in/riadhmnasri)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-7.7k%2B_followers-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/riadhmnasri)
[![Portfolio](https://img.shields.io/badge/Portfolio-riadh--mnasri.pro-black?style=flat-square&logo=vercel&logoColor=white)](https://www.riadh-mnasri.pro)
[![Blog](https://img.shields.io/badge/Blog-riadhmnasri.fr-orange?style=flat-square&logo=rss&logoColor=white)](https://www.riadhmnasri.fr)
[![Available](https://img.shields.io/badge/🟢_Disponible-Open%20to%20missions-brightgreen?style=flat-square)](https://linkedin.com/in/riadhmnasri)

### 📬 [Me contacter sur LinkedIn](https://linkedin.com/in/riadhmnasri) · TJM 700–900 €/j · Remote / Hybride Paris

</div>

---

## 📑 Sommaire

[About Me](#about-me) · [Expérience](#experience) · [IA en pratique](#ia-en-pratique) · [Tech Stack](#tech-stack) · [Formation](#formation) · [Certifications](#certifications) · [Open Source Libraries](#open-source-libraries) · [Ressources pédagogiques open source](#open-source-learning) · [Featured Projects](#featured-projects) · [Recommandations](#recommandations) · [Posts LinkedIn](#posts-linkedin) · [Blog](#blog) · [GitHub Stats](#github-stats) · [Contact](#contact)

---

<a id="about-me"></a>
## 👋 About Me

**Senior Tech Lead & Architect Java**, 20+ ans d'expérience dans la conception et le delivery de systèmes distribués critiques : finance de marché (Banking), énergie, e-commerce, assurance, des grands groupes aux startups.

Tech Lead d'équipes de 10+ développeurs (Banking, BforBank) sur des systèmes critiques temps réel traitant plusieurs millions de transactions. Modernisation d'architectures legacy, réduction de la dette technique et des incidents, delivery accéléré.

Backend Java/Kotlin/Spring Boot en architecture microservices (DDD, event-driven, hexagonale), cloud AWS/GCP/Terraform/Docker. Depuis 2024 j'intègre l'IA générative (Claude, MCP, agents autonomes) dans mes pratiques de développement.

Speaker (JUG Paris, Devoxx, BBL, meetups) et auteur de plusieurs articles techniques dans le magazine [Programmez](https://programmez.com). Français natif, anglais courant. Basé à Paris, en remote ou hybride.

---

<a id="experience"></a>
## 🧭 Expérience

Missions freelance délivrées via [WeHighTech](https://wehightech.org) (société fondée en 2017).

| Période | Entreprise | Rôle |
|---|---|---|
| Août 2026 – présent | Insurance | Senior Tech Lead & Architect |
| Jan 2024 – Août 2026 | Société Générale CIB (Banking) | Technical Leader Java Spark Azure AI |
| Mar 2022 – Fév 2024 | GRTgaz | Technical Leader Fullstack Java Angular AWS Terraform |
| Jan 2021 – Mar 2022 | Groupe Casino | Lead Backend Developer Java Kotlin GCP |
| Jun 2020 – Jan 2021 | Ministère de la Justice | Technical Leader Full Stack |
| Jan 2020 – Jun 2020 | Galeries Lafayette | Technical Leader Java Kotlin |
| Jan 2017 – Jan 2020 | Enedis | Senior Software Developer |
| Déc 2012 – Déc 2016 | BforBank | Java JEE Architect / Lead Developer (CDI) |

### Insurance · Senior Tech Lead & Architect

- Architecture full-stack de la plateforme de gestion du risque en assurance-crédit, développée en Kotlin sur Google Cloud Platform (GCP).
- Traduction des règles métier et conception de modèles de calcul du risque de défaut avec les équipes métier et techniques.
- Intégration des API Claude pour assister l’évaluation du risque et automatiser des étapes du processus de décision.

<sub>[Profil LinkedIn](https://fr.linkedin.com/in/riadhmnasri) · [Détails de la mission](https://riadh-mnasri.pro/)</sub>

<sub>Historique complet et détails de mission → [portfolio](https://www.riadh-mnasri.pro)</sub>

---

<a id="ia-en-pratique"></a>
## 🤖 IA en pratique

Pas juste des badges : voici comment l'IA générative s'intègre concrètement à mon quotidien de dev.

- **En mission** : intégration de Claude/Copilot dans le cycle de dev (Banking : N/A de vélocité), et chez Insurance construction de modèles de risque de crédit assistés par les APIs Claude
- **[Tarmac](https://github.com/riadh-mnasri/tarmac)** : atelier que j'ai construit pour éditer, valider et lancer mes propres skills/agents Claude Code, avec streaming des résultats et historique des runs
- **[Hexray](https://github.com/riadh-mnasri/hexray)** : CLI d'audit d'architecture où Claude synthétise les findings bruts en résumé exécutif lisible par un client
- **[terraform-change-review](https://github.com/riadh-mnasri/terraform-change-review)** : revue de plans Terraform en Kotlin avec le SDK MCP Java officiel. Des règles déterministes produisent les findings, Claude les explique via des outils MCP en lecture seule, et les mêmes règles tournent sans LLM en CI
- **[Claude Agentic Handbook](https://github.com/riadh-mnasri/claude-agentic-handbook)** : guide de référence en 15 chapitres pour construire des agents Claude, de la première requête API à la production, avec des exemples exécutables et testés en Python, TypeScript et Kotlin
- **Serveurs MCP maison** : [ecoledirecte-mcp](https://github.com/riadh-mnasri/ecoledirecte-mcp) (notes, devoirs et absences de mes enfants) et [ffe-mcp](https://github.com/riadh-mnasri/ffe-mcp) (tournois d'échecs homologués FFE), pour interroger directement depuis Claude des sites qui n'exposent aucune API publique
- **Spec-Driven Development** : avant toute génération de code, Claude pose des questions pour clarifier le besoin, puis les specs vivent dans des fichiers Markdown qui pilotent le travail des agents
- **Outillage perso** : une trentaine de skills Claude Code maison (revue de code, veille dépendances/sécurité, suivi de déploiements) qui pilotent mon propre portefeuille de projets au quotidien

---

<a id="tech-stack"></a>
## 🛠️ Tech Stack

### Backend
![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-OIDC%20%7C%20OAuth2-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.7-02303A?style=flat-square&logo=gradle&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

### Architecture & Messaging
![Microservices](https://img.shields.io/badge/Microservices-DDD%20%7C%20Hexagonal-0081CB?style=flat-square)
![Kafka](https://img.shields.io/badge/Apache_Kafka-Event--driven-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-Big_Data-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![REST](https://img.shields.io/badge/REST-OpenAPI%203-85EA2D?style=flat-square&logo=swagger&logoColor=black)

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-17-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### AI & Agents
![Claude AI](https://img.shields.io/badge/Claude_AI-Sonnet_5-8B5CF6?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-MCP%20%7C%20Hooks%20%7C%20Skills-8B5CF6?style=flat-square)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-Microsoft-5E5E5E?style=flat-square&logo=microsoft)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)

### En exploration
[![Rust](https://img.shields.io/badge/Rust-Learning-CE422B?style=flat-square&logo=rust&logoColor=white)](https://github.com/riadh-mnasri/learning-rust)
[![Go](https://img.shields.io/badge/Go-Learning-00ADD8?style=flat-square&logo=go&logoColor=white)](https://github.com/riadh-mnasri/go-primer)

### Cloud & DevOps
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20RDS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-Platform-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-AKS-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-K8s-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Deploy-000000?style=flat-square&logo=vercel&logoColor=white)

---

<a id="formation"></a>
## 🎓 Formation

| Diplôme | École | Année |
|---------|-------|-------|
| **Executive Master · Stratégie de la Transformation Numérique** | 🏛️ **École Polytechnique** | 2024 |
| **Diplôme d'Ingénieur en Informatique** | 🏛️ **EMI** | 2004 |

---

<a id="certifications"></a>
## 🏆 Certifications

### ⭐ Certifications clés

| Certification | Organisme | Année |
|--------------|-----------|-------|
| **Spring Certified Professional** | VMware | 2012 |
| **Sun Certified Java Programmer (SCJP)** | Sun Microsystems | 2007 |
| **Développeur Augmenté par l'IA Générative** | SFEIR Institute | 2025 |
| **Claude Code in Action** | Anthropic | 2026 |
| Gen AI: Unlock Foundational Concepts | Google Cloud | 2025 |
| Kotlin for Java Developers | Coursera | 2020 |

<details>
<summary>📋 Autres formations (14)</summary>

| Certification | Organisme | Année |
|--------------|-----------|-------|
| Claude Code 101 | Anthropic | 2026 |
| Introduction to Subagents | Anthropic | 2026 |
| Introduction to Agent Skills | Anthropic | 2026 |
| Découvrir Claude IA d'Anthropic | LinkedIn | 2026 |
| IA : au-delà du chatbot | Google Cloud | 2025 |
| L'essentiel d'Apache Spark | LinkedIn | 2024 |
| Introduction to Generative AI | Google | 2023 |
| Introducing Semantic Kernel | LinkedIn | 2023 |
| Se lancer dans le recrutement indépendant | LinkedIn | 2023 |
| Découvrir Terraform | LinkedIn | 2022 |
| Software Architecture: Domain-Driven Design | LinkedIn | 2021 |
| L'essentiel de Google Cloud Platform | LinkedIn | 2021 |
| Javascript: La formation ULTIME | Udemy | 2020 |
| Angular par la pratique | Udemy | 2020 |

</details>

---

<a id="open-source-libraries"></a>
## 📦 Open Source Libraries

### ♟️ [kotlin-chess-tournament](https://github.com/riadh-mnasri/kotlin-chess-tournament)
> Swiss-system chess tournament pairing, Elo rating and standings for Kotlin/JVM

[![Build](https://github.com/riadh-mnasri/kotlin-chess-tournament/actions/workflows/ci.yml/badge.svg)](https://github.com/riadh-mnasri/kotlin-chess-tournament/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/riadh-mnasri/kotlin-chess-tournament/blob/main/LICENSE)
[![Kotlin](https://img.shields.io/badge/Kotlin-JVM-7F52FF?style=flat-square&logo=kotlin)](https://github.com/riadh-mnasri/kotlin-chess-tournament)

- Swiss pairing (Dutch variant), bye handling, color balancing
- Elo rating calculation and final standings with tiebreaks (Buchholz, Sonneborn-Berger)
- Fills a gap on the JVM/Kotlin side: the only existing Swiss pairing implementations are in C++/Pascal or JavaScript

### 🏦 [kotlin-counterparty-risk](https://github.com/riadh-mnasri/kotlin-counterparty-risk)
> Counterparty credit risk exposure, expected loss and CVA for Kotlin/JVM (teaching/prototyping tool)

[![Build](https://github.com/riadh-mnasri/kotlin-counterparty-risk/actions/workflows/ci.yml/badge.svg)](https://github.com/riadh-mnasri/kotlin-counterparty-risk/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/riadh-mnasri/kotlin-counterparty-risk/blob/main/LICENSE)
[![Kotlin](https://img.shields.io/badge/Kotlin-JVM-7F52FF?style=flat-square&logo=kotlin)](https://github.com/riadh-mnasri/kotlin-counterparty-risk)

- Exposure at default (EAD) via a simplified Basel comprehensive approach with regulatory haircuts, for SFTs
- Expected Loss and simplified CVA
- Credit limit check (OK / WARNING / BREACH), end-to-end `BigDecimal` arithmetic
- Fills a gap in Kotlin/JVM between `finmath-lib`/`Strata` (general analytics) and full regulatory engines

---

<a id="open-source-learning"></a>
## 📚 Ressources pédagogiques open source

| Projet | Contenu | Stack |
|---|---|---|
| 📘 [Claude Agentic Handbook](https://github.com/riadh-mnasri/claude-agentic-handbook) | Guide de référence des agents Claude et des workflows agentiques : 15 chapitres et 14 exemples exécutables, testés hors ligne sans clé API | Python · TypeScript · Kotlin · MCP |
| 🥋 [coding-dojo-katas](https://github.com/riadh-mnasri/coding-dojo-katas) | Les 61 katas de codingdojo.org résolus en Kotlin en TDD strict : un commit par étape rouge/vert/refactor, historique vérifié par la CI | Kotlin · JUnit 5 |

---

<a id="featured-projects"></a>
## 🚀 Featured Projects

### Réalisations récentes

| Aperçu | Projet |
|---|---|
| <img src="./assets/screenshots/keycloak-lab.jpg" alt="Première leçon de Keycloak Lab" width="260"> | **[Keycloak Lab](https://keycloak-lab.vercel.app)** : formation bilingue à Keycloak pour les développeurs, en neuf leçons autour d’une boutique en ligne (SSO, realm, clients, PKCE, jetons, rôles, comptes de service), avec quiz, simulateur de configuration et comparatif OAuth 2.0, OpenID Connect et SAML. Le site est installable sur mobile et fonctionne hors ligne. |
| <img src="./assets/screenshots/codex-academy.jpg" alt="Accueil de Codex Academy" width="260"> | **[Codex Academy](https://codex-academy-umber.vercel.app)** — Formation bilingue sur Codex, de la CLI et de la configuration aux workflows MCP et cloud, avec quiz et projets guidés. Le site est installable sur mobile. |
| <img src="./assets/screenshots/copilot-academy.jpg" alt="Accueil de Copilot Academy" width="260"> | **[Copilot Academy](https://copilot-academy-gamma.vercel.app)** — Formation bilingue sur GitHub Copilot dans l’IDE, la CLI et le cloud, avec exercices, projets guidés et examen blanc. Le site est installable sur mobile. |
| <img src="./assets/screenshots/claude-agentic-handbook.jpg" alt="Accueil de Claude Agentic Handbook" width="260"> | **[Claude Agentic Handbook](https://claude-agentic-handbook.vercel.app)** — Le guide sur les agents Claude se consulte désormais en français et en anglais sur un site installable sur mobile. |
| <img src="./assets/screenshots/agent-studio.jpg" alt="Suivi des sessions dans Agent Studio" width="260"> | **[Agent Studio](https://github.com/riadh-mnasri/agent-studio)** — Console web locale pour lancer et suivre les sessions Codex et Claude Code, avec historique des tâches et sauvegarde du contexte de projet. |
| <img src="./assets/screenshots/formation-claude.jpg" alt="Exercice Kotlin dans le guide de formation Claude Code" width="260"> | **[Formation pratique Claude Code](https://github.com/riadh-mnasri/formation-claude)** — Parcours pratique du ticket Kotlin aux tests, complété par un atelier RAG Java et un exemple MCP sur des données fictives. |
| <img src="./assets/screenshots/riatodo.jpg" alt="Liste de tâches RiaTodo sur mobile" width="140"> | **[RiaTodo](https://riatodo.vercel.app)** — Liste de tâches installable sur mobile, avec trois niveaux de priorité et accès hors ligne. |
| <img src="./assets/screenshots/claude-cert-studio.jpg" alt="Accueil de Claude Cert Studio" width="260"> | **[Claude Cert Studio](https://certclaude.vercel.app)** — Préparation aux parcours Developer et Architect de Claude avec des ateliers et des examens blancs chronométrés. |
| <img src="./assets/screenshots/stock-market-starter.jpg" alt="Accueil de Stock Market Starter" width="260"> | **[Stock Market Starter](https://stock-market-starter.vercel.app)** — Parcours d’initiation à la Bourse avec exercices sur les ETF, simulation d’ordres et cas pratique guidé. |
| <img src="./assets/screenshots/english-on-air.jpg" alt="Catalogue audio English on Air" width="260"> | **[English on Air](https://englishonair.vercel.app)** — Dialogues audio du niveau A2 au B2, avec transcriptions synchronisées, traduction française et quiz corrigés. |
| <img src="./assets/screenshots/rianews.jpg" alt="Brief RiaNews sur mobile" width="130"> <img src="./assets/screenshots/rianews-latest.jpg" alt="Fil de dépêches sur mobile" width="130"> | **[RiaNews](https://rianews.vercel.app/fr)** — Application d’actualité installable, avec des synthèses par thème, du contexte à déplier et un fil de dépêches actualisé. |
| <img src="./assets/screenshots/terraform-change-review.jpg" alt="Rapport de revue Terraform sur un plan d’exemple" width="260"> | **[Terraform Change Review v0.1.0](https://github.com/riadh-mnasri/terraform-change-review/releases/tag/v0.1.0)** — Revue de plans Terraform en Kotlin/JVM. Les mêmes règles déterministes alimentent la CLI pour la CI et le serveur MCP en lecture seule pour Claude Code. |

[RiaInvestor](https://github.com/riadh-mnasri/investment-advisor) propose un tableau de suivi des marchés et des simulateurs de taille de position et de versements réguliers. L’instance hébergée est protégée par mot de passe.

### 🩻 [Hexray](https://github.com/riadh-mnasri/hexray) ![Active](https://img.shields.io/badge/🔥-Active-brightgreen?style=flat-square)
> CLI d'audit d'architecture pour projets TypeScript/Kotlin · rapport HTML avec résumé exécutif généré par Claude

<img src="./assets/screenshots/hexray.jpg" alt="Exemple de rapport Hexray" width="600">
<sub>Exemple illustratif (résumé et findings de démonstration, structure réelle du rapport)</sub>

[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/riadh-mnasri/hexray)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://github.com/riadh-mnasri/hexray)
[![Claude AI](https://img.shields.io/badge/Claude_AI-synth%C3%A8se-8B5CF6?style=flat-square)](https://github.com/riadh-mnasri/hexray)
[![Hexagonal](https://img.shields.io/badge/Architecture-Hexagonal-0081CB?style=flat-square)](https://github.com/riadh-mnasri/hexray)

- Détecte violations de couches (domaine/infrastructure), cycles de dépendances, ratio de la pyramide de tests, fraîcheur des dépendances
- Priorise les findings et les fait synthétiser par Claude en résumé exécutif avec recommandations
- Rapport HTML autonome, pensé pour être lisible par un client ou un recruteur en quelques secondes
- Architecture hexagonale : domaine pur, ports/adapters (dependency-cruiser, Claude ; Detekt/ArchUnit à venir)

---

### 🛫 [Tarmac](https://github.com/riadh-mnasri/tarmac) ![Active](https://img.shields.io/badge/🔥-Active-brightgreen?style=flat-square)
> Atelier visuel pour créer, valider, lancer et suivre des skills et agents Claude Code


[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/riadh-mnasri/tarmac)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/riadh-mnasri/tarmac)
[![Claude Code](https://img.shields.io/badge/Claude_Code-MCP%20%7C%20Skills-8B5CF6?style=flat-square)](https://github.com/riadh-mnasri/tarmac)

- Éditeur avec validation en direct du frontmatter YAML des skills et agents
- Lanceur qui exécute réellement le skill via le CLI officiel `claude`, avec streaming des résultats
- Historique de chaque run (résultat, durée, coût)

---

### 🧾 [terraform-change-review](https://github.com/riadh-mnasri/terraform-change-review) ![Nouveau](https://img.shields.io/badge/🆕-Nouveau-blue?style=flat-square)
> Revue de plans Terraform fondée sur des preuves, pour Claude Code et la CI

[![CI](https://github.com/riadh-mnasri/terraform-change-review/actions/workflows/ci.yml/badge.svg)](https://github.com/riadh-mnasri/terraform-change-review/actions/workflows/ci.yml)
[![Release](https://img.shields.io/badge/release-v0.1.0-blue?style=flat-square)](https://github.com/riadh-mnasri/terraform-change-review/releases/tag/v0.1.0)
[![Kotlin](https://img.shields.io/badge/Kotlin-JVM-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://github.com/riadh-mnasri/terraform-change-review)
[![Terraform](https://img.shields.io/badge/Terraform-plan_review-7B42BC?style=flat-square&logo=terraform&logoColor=white)](https://github.com/riadh-mnasri/terraform-change-review)
[![MCP](https://img.shields.io/badge/Claude_Code-MCP-8B5CF6?style=flat-square)](https://github.com/riadh-mnasri/terraform-change-review)

- Transforme un plan Terraform local en revue déterministe : chaque finding indique la règle, la ressource, la sévérité, la preuve avant/après et la vérification à faire ensuite
- Repère ce qui mérite l'attention du relecteur (remplacement de ressource, règle firewall élargie, rôle sensible, mécanisme de récupération désactivé), avec des checks spécialisés sur Google Cloud
- Outils MCP en lecture seule pour que Claude explique les findings, sans jamais pouvoir appliquer de changement ; en CI, un seuil de sévérité fait échouer le build
- [Télécharger la v0.1.0](https://github.com/riadh-mnasri/terraform-change-review/releases/tag/v0.1.0) (JAR et sommes de contrôle) · [Documentation](https://github.com/riadh-mnasri/terraform-change-review/wiki) · [GitHub Discussions](https://github.com/riadh-mnasri/terraform-change-review/discussions)

---

### Autres projets

| Aperçu | Projet | Description | Stack |
|---|---|---|---|
| <img src="./assets/screenshots/missionmatch.jpg" alt="Dashboard MissionMatch" width="200"> | 🧩 [MissionMatch](https://github.com/riadh-mnasri/missionmatch) | Démonstrateur DDD, Hexagonal, TDD/BDD et Event-driven pour le matching freelance/missions | Kotlin · Spring Boot · Angular · Kafka · Terraform |
| <img src="./assets/screenshots/taskly.jpg" alt="Tableau Kanban Taskly" width="200"> | 📋 [Taskly](https://taskly-frontend-brown.vercel.app) | App de gestion de tâches gamifiée pour collégiens ([démo](https://taskly-frontend-brown.vercel.app)) · ⚠️ démo en ligne actuellement en page blanche, capture prise en local | Kotlin · Spring Boot · Angular · PostgreSQL |
| <img src="./assets/screenshots/claude-expert.jpg" width="200"> | 🎓 [Claude Expert](https://claude-expert.vercel.app) | Formation interactive Claude Code · 12 modules, 144 questions de quiz | Next.js · TypeScript · Tailwind |
| <img src="./assets/screenshots/aceready.jpg" width="200"> | 🎯 [AceReady](https://aceready.vercel.app) | Entraînement aux entretiens techniques Java/Cloud/Data/IA, correction avec pièges classiques ([démo](https://aceready.vercel.app)) | Next.js · TypeScript · Tailwind |
| <img src="./assets/screenshots/portfolio.jpg" alt="Accueil du portfolio" width="200"> | 🌐 [my-portfolio](https://github.com/riadh-mnasri/riadh-mnasri-portfolio) | Code source de mon portfolio personnel ([riadh-mnasri.pro](https://www.riadh-mnasri.pro)) | Next.js 16 · Framer Motion |
| <img src="./assets/screenshots/wehightech.jpg" alt="Accueil de WeHighTech" width="200"> <br> <img src="./assets/screenshots/wehightech-ai.jpg" alt="Ressources publiques sur l’IA de WeHighTech" width="200"> | 🏢 [WeHighTech](https://wehightech.org/fr) | Site bilingue de conseil en architecture logicielle et en IA, avec une sélection de ressources sur Agent Studio, la formation Claude Code et Terraform Change Review. | Next.js 16 · React 19 · Tailwind CSS 4 |
| <img src="./assets/screenshots/ecoledirecte-mcp.jpg" alt="Dépôt public EcoleDirecte MCP" width="200"> | 🏫 [ecoledirecte-mcp](https://github.com/riadh-mnasri/ecoledirecte-mcp) | Serveur MCP pour interroger un compte EcoleDirecte (notes, devoirs, absences, messages) depuis Claude, en local, sans partager ses identifiants | TypeScript · MCP |
| <img src="./assets/screenshots/ffe-mcp.jpg" alt="Documentation du serveur FFE MCP" width="200"> | ♞ [ffe-mcp](https://github.com/riadh-mnasri/ffe-mcp) | Serveur MCP pour interroger les données publiques de la Fédération Française des Échecs (joueurs, tournois, classements) depuis Claude | TypeScript · MCP |
| <img src="./assets/screenshots/skillcert-ai.jpg" alt="Accueil SkillCert AI" width="200"> | 🏅 [SkillCert AI](https://skillcert-ai-eight.vercel.app) | Préparation aux certifications IA (Anthropic, OpenAI, AWS, GCP, Azure) : cours, fiches, QCM et examens blancs, FR/EN ([démo](https://skillcert-ai-eight.vercel.app)) | Next.js · TypeScript · Tailwind |
| <img src="./assets/screenshots/code-wrapped.jpg" alt="Carte code-wrapped" width="200"> | 🎁 [code-wrapped](https://code-wrapped-rm.vercel.app) | Mon année de code façon Spotify Wrapped : analyse des repos git locaux et 10 cartes partageables avec export PNG ([démo](https://code-wrapped-rm.vercel.app)) | Next.js · TypeScript · Tailwind |
| <img src="./assets/screenshots/rust-primer.jpg" alt="Accueil du parcours RustPrimer" width="200"> | 🦀 [RustPrimer](https://rust-primer.vercel.app) | Parcours bilingue pour apprendre Rust en construisant [riskforge](https://github.com/riadh-mnasri/riskforge), un cahier d’exercices pour construire un moteur Monte Carlo de risque de contrepartie ([démo](https://rust-primer.vercel.app)) | Rust · Next.js · TypeScript |
| <img src="./assets/screenshots/bonk-arena.jpg" alt="Écran d’accueil de Bonk Arena" width="200"> | 🥊 [Bonk Arena](https://bonk-arena-fawn.vercel.app) | Jeu de combat 2D cartoon pour enfants : quatre personnages originaux, coups spéciaux, mode 1 joueur contre l’ordinateur ou 2 joueurs en local, manettes et tactile, FR/EN ([démo](https://bonk-arena-fawn.vercel.app)) | Next.js 16 · Canvas · TypeScript |
| <img src="./assets/screenshots/chatterway.jpg" alt="Choix de la langue dans Chatterway" width="200"> | 🧳 [Chatterway](https://chatterway.vercel.app) | Guide de conversation pour voyager : les phrases essentielles en anglais, espagnol, allemand, italien, chinois et japonais, classées par situation, avec favoris ([démo](https://chatterway.vercel.app)) | Next.js 16 · TypeScript · Tailwind CSS 4 |
| <img src="./assets/screenshots/bourse-invest.jpg" alt="Accueil de BourseInvest" width="200"> | 📈 [BourseInvest](https://bourse-invest.vercel.app) | Guide bilingue sur les bases de la Bourse, les enveloppes fiscales françaises (PEA, CTO, assurance-vie) et la construction d’une routine d’investisseur ([démo](https://bourse-invest.vercel.app)) | Next.js 16 · TypeScript · Tailwind CSS 4 |
| <img src="./assets/screenshots/go-primer.jpg" alt="Parcours GoPrimer" width="200"> | 🐹 [GoPrimer](https://go-primer.vercel.app) | Parcours bilingue pour apprendre Go de zéro : modules progressifs, exercices pratiques et suivi de progression ([démo](https://go-primer.vercel.app)) | Go · Next.js · TypeScript |

---

<a id="posts-linkedin"></a>
## ✍️ Derniers posts LinkedIn

<sub>Mis à jour manuellement via [GitHub Action](.github/workflows/linkedin-posts.yml) (pas de flux RSS public LinkedIn)</sub>

<!-- LINKEDIN-POSTS:START -->
- [Guide pratique pour créer et mettre en production des agents Claude](https://fr.linkedin.com/posts/riadhmnasri_claude-agent-llm-activity-7521693885966876672-zjxT) · 29 Oct 2026
- [Spec-Driven Development : clarifier le besoin avec Claude avant de générer la moindre ligne de code](https://www.linkedin.com/feed/update/urn:li:activity:7510411774932742145/) · 28 Sep 2026
- [J'ai construit deux serveurs MCP pour mon usage personnel : EcoleDirecte et tournois FFE](https://www.linkedin.com/feed/update/urn:li:activity:7504272630229708801/) · 11 Sep 2026
- [J'ai fini de lire le livre "Agentic Coding with Claude Code" d'Eden Marco](https://www.linkedin.com/posts/riadhmnasri_claude-ai-sdd-activity-7498082902639841282-NUAd) · 26 Aug 2026
- [Après plus de 20 ans de développement, je ne pensais pas qu'un assistant IA allait encore me faire évoluer dans ma façon de travailler](https://www.linkedin.com/posts/riadhmnasri_apr%C3%A8s-plus-de-20-ans-de-d%C3%A9veloppement-je-activity-7484726238239068160-JU5W) · 19 Jul 2026
<!-- LINKEDIN-POSTS:END -->

---

<a id="blog"></a>
## 📝 Derniers articles du blog

<!-- BLOG-POSTS:START -->
- 📄 [CI/CD + GitHub Actions + Azure](https://techpassionsharing.com/2026/06/05/ci-cd-github-actions-azure/) · *05 Jun 2026*
- 📄 [Kubernetes sur Azure avec Terraform : Du Concept à la Mise en Production](https://techpassionsharing.com/2026/06/04/kubernetes-sur-azure-avec-terraform-du-concept-a-la-mise-en-production/) · *04 Jun 2026*
- 📄 [Maîtriser les Skills Claude et les Adapter à GitHub Copilot : Un Guide Pratique pour Développeurs](https://techpassionsharing.com/2026/06/04/maitriser-les-skills-claude-et-les-adapter-a-github-copilot-un-guide-pratique-pour-developpeurs/) · *04 Jun 2026*
<!-- BLOG-POSTS:END -->

---

<a id="github-stats"></a>
## 📊 GitHub Stats

<div align="center">

![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=riadh-mnasri&theme=github_dark)
![GitHub Streak](./assets/stats/streak.svg)

</div>

<details>
<summary>📈 Plus de stats (langages, activité, trophées)</summary>

<div align="center">

![Top Languages](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riadh-mnasri&theme=github_dark)
![Most Committed](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=riadh-mnasri&theme=github_dark)
![Profile Details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riadh-mnasri&theme=github_dark)
![Activity Graph](./assets/stats/activity-graph.svg)

[![Trophies](https://github-trophies.vercel.app/?username=riadh-mnasri&theme=darkhub&no-frame=true&margin-w=8&rank=SECRET,SSS,SS,S,AAA,AA,A,B)](https://github.com/riadh-mnasri)

</div>

</details>

---

<a id="recommandations"></a>
## 🗣️ Ils me recommandent

> « J'ai eu le privilège de travailler avec Riadh chez BforBank. Riadh est passionné par son travail. Il aime apprendre de nouvelles techniques et de nouvelles technologies pour s'améliorer. Il est capable de s'intégrer parfaitement dans n'importe quel environnement. »
>
> **Dimitri Kahn** · Développeur Full Stack chez Edelia (Groupe EDF) · a travaillé avec Riadh dans la même équipe

> « Riadh est un développeur Java et Kotlin solide et passionné. La qualité et le travail bien fait sont très importants pour lui. Il aime aussi découvrir et explorer de nouveaux frameworks et technologies. C'est également un excellent intervenant pour partager ses connaissances lors d'événements tech (comme les BBL, Brown Bag Lunch). Si vous cherchez un développeur senior solide, je vous recommande chaleureusement Riadh. »
>
> **Romain Schlick** · Technical Leader & Senior Developer (Java/Kotlin/Spring/AWS) · a travaillé avec Riadh dans la même équipe

> « Riadh a travaillé dans mon équipe sur des projets stratégiques et a su démontrer pendant sa mission un goût évident pour la technique ainsi qu'une prise de recul et une analyse génératrices d'une véritable valeur ajoutée. J'ai par ailleurs apprécié la personnalité de Riadh qui a très bien intégré une équipe en place tout en proposant et défendant ses opinions de façon constructive. »
>
> **David Martin** · Customer Success, Professional Services, Presales & Support Director · manager direct de Riadh

<sub>Recommandations issues de LinkedIn · [voir toutes mes recommandations →](https://linkedin.com/in/riadhmnasri)</sub>

---

<a id="contact"></a>
## 💬 Contact & Mission

Disponible pour des missions **Tech Lead Java / Architecte** en **remote / hybride**.

**TJM : 700–900 €/j** · Missions longues durée · Remote / Hybride · Paris

[![LinkedIn](https://img.shields.io/badge/Me_contacter_sur_LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/riadhmnasri)
[![Portfolio](https://img.shields.io/badge/Voir_mon_portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://www.riadh-mnasri.pro)
[![Blog](https://img.shields.io/badge/Lire_mon_blog_tech-FF6B35?style=flat-square&logo=rss&logoColor=white)](https://www.riadhmnasri.fr)

---

<div align="center">
  <i>Built with ❤️ by Riadh MNASRI</i>
  <br>
  <sub><!-- LAST-CHECK:START -->Dernière vérification automatique : 17 Dec 2026<!-- LAST-CHECK:END --></sub>
</div>
