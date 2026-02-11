# 📁 `var/` — Stockage interne & technique

## 🎯 Rôle du dossier
Le dossier `var/` est l’espace **privé** du projet Symfony.

👉 Tout ce qui se trouve ici :
- **n’est PAS accessible depuis le navigateur**
- est destiné au **backend**
- peut être supprimé/recréé sans casser le code (sauf données métier stockées volontairement)

🧠 **Image mentale**
> `var/`, c’est l’**arrière-boutique du PokéMart** :  
> clients interdits, employés seulement.

---

## 📦 Contenu par défaut
Symfony y met automatiquement :
- `var/cache/` → cache applicatif
- `var/log/` → logs

Tu ne touches jamais à ces dossiers manuellement.

---

## ✅ Ce qu’on met DANS `var/`
Tout ce qui est :
- généré par l’application
- sensible
- temporaire ou métier backend

### Exemples courants
```txt
var/
├─ storage/
│  ├─ invoices/        # factures PDF
│  ├─ certificates/    # certificats générés
│  └─ imports/         # fichiers d’import
├─ tmp/                # fichiers temporaires
└─ exports/            # CSV / exports internes
```

🎮 Pokémon :
- `var/storage/invoices/INV-00042.pdf`
- `var/exports/pokedex.csv`

---

## ❌ Ce qu’on ne met PAS dans `var/`
- ❌ fichiers devant être accessibles via une URL
- ❌ assets front (CSS / JS / images publiques)
- ❌ code PHP

👉 Si le navigateur doit y accéder → **ce n’est pas `var/`**.

---

## 🔐 Bonnes pratiques
- toujours stocker les fichiers sensibles dans `var/`
- servir les fichiers via un **Controller** (download sécurisé)
- organiser par **feature**
- ne jamais hardcoder les chemins (utiliser des paramètres)

Ex :
```yaml
parameters:
  storage_dir: '%kernel.project_dir%/var/storage'
```

---

## 📌 Résumé ultra court
- `var/` = privé, backend, sécurisé
- jamais accessible depuis le web
- parfait pour PDFs, exports, imports
