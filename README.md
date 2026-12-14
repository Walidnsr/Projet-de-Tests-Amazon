<p align="center">
  <img src=".github/readme/banner.svg" alt="Tests E2E Amazon" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Gherkin-BDD-23D96C?style=for-the-badge&logo=cucumber&logoColor=white"/>
  <img src="https://img.shields.io/badge/Page_Object_Model-555?style=for-the-badge"/>
</p>

---

## ✨ Le projet

Une suite de **tests end-to-end automatisés** qui valide les parcours clés d'**Amazon.fr** avec **Playwright** : navigation, recherche, création de compte et gestion du panier. Les scénarios sont décrits en **Gherkin** (BDD) et le code suit le pattern **Page Object Model**.

<p align="center">
  <img src=".github/readme/shot-1.png" alt="Rapport Playwright" width="92%"/>
</p>

## 🧪 Couverture des tests

| Domaine | Scénarios |
|---|---|
| 🏠 **Page d'accueil** | Logo, barre de recherche, icône panier, liens Compte, Aide, Retours et commandes, footer |
| 🔍 **Recherche** | Barre de recherche, recherche par catégorie, filtres |
| 👤 **Compte** | Création de compte, connexion (e-mail existant et inexistant), déconnexion |
| 🛒 **Panier** | Ajout, suppression, vérification des quantités |

**18 scénarios Gherkin**, avec des tests positifs et négatifs.

## 🏗️ Architecture

```mermaid
flowchart LR
    F[📝 Features<br/>Gherkin] --> T[🧪 Tests<br/>Playwright]
    T --> P[📦 Page Objects<br/>Home · Search · Cart · Login…]
    P --> S[🌐 Amazon.fr]
    T --> R[📊 Rapport et traces]
```

```
Test_Amazone_1.0/
├── Features/   # Scénarios BDD (.feature)
├── Fixture/    # Configuration Playwright
├── pages/      # Page Object Models
└── tests/      # Specs Playwright
```

## ▶️ Lancer les tests

```bash
cd Test_Amazone_1.0
npm install
npx playwright install
npx playwright test          # toute la suite
npx playwright test --ui     # mode interactif avec traces
```

## 👤 Auteur

**[Walid NASSIR ELHAK](https://github.com/Walidnsr)**

<p align="center">
  <a href="https://www.linkedin.com/in/walid-nassir-elhak-0a4870224/"><img src="https://img.shields.io/badge/LinkedIn-Walid_NASSIR_ELHAK-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>
