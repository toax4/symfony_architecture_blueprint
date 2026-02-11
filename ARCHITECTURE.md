# 🏗️ Architecture du projet Symfony (Mentorat Dev)

Ce document explique **la structure globale du projet**, le rôle de chaque dossier  
et comment les différentes couches interagissent entre elles.

🧠 **Objectif**
- comprendre rapidement le projet
- savoir *où mettre quoi*
- onboarder un nouveau développeur efficacement

🎮 **Fil rouge** : Pokémon (combat, factures PokéMart, certificats, etc.)

---

## 🧭 Vue d’ensemble (flux principal)

```
HTTP Request
   ↓
Controller
   ↓
ValueResolver (optionnel)
   ↓
Service (logique métier)
   ↓
Repository → Entity (DB)
   ↓
Service
   ↓
(Event / Message / Command)
   ↓
Twig (Page / PDF / Email)
```

👉 Chaque couche a **une responsabilité claire**.

---

## 📂 `src/` – Le cœur applicatif

### 🧠 `Controller/`
- point d’entrée HTTP
- très peu de logique
- délègue au Service

➡️ *“Je reçois une requête et je rends une réponse”*

---

### 🧠 `Service/`
- cœur métier (use-cases)
- orchestre Entities, Repositories, transactions, messages

➡️ *“Que faut-il faire pour répondre au besoin ?”*

---

### 🗄️ `Repository/`
- accès DB uniquement
- requêtes Doctrine / QueryBuilder

➡️ *“Où trouver les données ?”*

---

### 🧬 `Entity/`
- objets persistés
- état + invariants simples

➡️ *“Je suis cohérent”*

---

### 🔄 `Message/` & `MessageHandler/`
- intentions async (queue)
- exécution différée (mail, PDF, export)

➡️ *“Fais-le plus tard”*

---

### 👂 `EventSubscriber/`
- comportements transversaux
- audit, logs, sécurité, locale

➡️ *“J’observe ce qui se passe”*

---

### 🧩 `Http/ValueResolver/`
- transforme paramètres HTTP → objets
- évite les `find()` dans les Controllers

➡️ *“Je traduis l’URL en objet”*

---

### 🛡️ `Validator/`
- règles de validation
- bloque les données invalides

➡️ *“Est-ce valide ?”*

---

### 🧰 `Utils/`
- outils génériques
- sans métier, sans DB, sans HTTP

➡️ *“Je rends service partout”*

---

## 🎨 `templates/` – La couche présentation

### 🗺️ `layouts/`
- squelettes de pages (structure globale)

### 🧱 `components/`
- briques UI réutilisables (`<x-... />`)

### 🧩 `partials/`
- morceaux structurels partagés (menu, footer)

### 📄 `pages/`
- pages finales rendues par les Controllers

### ✉️ `emails/`
- templates d’emails

### 🖨️ `pdfs/`
- documents PDF officiels

### 🧪 `macros/`
- HTML réutilisable “light”

---

## 🧠 Règles d’or de l’architecture

### ✅ À faire
- 1 classe = 1 responsabilité
- nommer explicitement (`WinGymBattleService`)
- déléguer plutôt que tout faire au même endroit
- documenter avec des README par dossier

### ❌ À éviter
- logique métier dans Twig
- DB dans les Controllers
- classes “fourre-tout”
- Utils métier déguisés

---

## 🧪 Tests (vue globale)

- **Unit** → Services, Utils, Validators
- **Integration** → Repositories, transactions
- **E2E (Panther)** → Pages, parcours utilisateurs

---

## 🏁 Conclusion

Cette architecture vise :
- la **lisibilité**
- la **maintenabilité**
- la **scalabilité**
- la **transmission du savoir**

👉 Si tu hésites où placer du code, pose-toi la question :
> *“Quelle est la responsabilité principale de ce code ?”*

La réponse t’indiquera le bon dossier.

---

💙 Architecture pensée pour apprendre, durer et évoluer.
