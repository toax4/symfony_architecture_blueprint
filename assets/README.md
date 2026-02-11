# 📁 `assets/` — Sources front (CSS / JS)

## 🎯 Rôle du dossier
Le dossier `assets/` contient **les sources front** de ton application :
- CSS / SCSS
- JavaScript / TypeScript
- images utilisées par le front

👉 Ce sont des **fichiers source**, jamais servis directement au navigateur.

🧠 **Image mentale**
> `assets/`, c’est le **laboratoire** :  
> on y prépare les potions (build),  
> mais on ne les vend pas directement.

---

## ✅ Ce qu’on met DANS `assets/`
- CSS / SCSS
- JS / TS
- composants front
- images utilisées par le build

### Structure recommandée
```txt
assets/
├─ styles/
│  ├─ app.scss
│  ├─ components/
│  └─ pages/
├─ js/
│  ├─ app.ts
│  ├─ vue/
│  │  └─ components/
│  └─ pages/
└─ images/
```

👉 Organisation **par responsabilité**, comme `templates/`.

---

## 🔄 Lien avec `public/`
Les fichiers de `assets/` sont :
- copiés / compilés / minifiés
- vers `public/` via :
  - AssetMapper
  - Webpack Encore
  - Vite

Ex :
```txt
assets/styles/app.scss
↓
public/build/app.css
```

Le navigateur ne voit **que `public/`**.

---

## ❌ Ce qu’on ne met PAS dans `assets/`
- ❌ fichiers PHP
- ❌ fichiers générés (PDF, CSV)
- ❌ fichiers déjà compilés (`.css` final)
- ❌ fichiers accessibles directement via URL

---

## 🧠 Bonnes pratiques
- une entry = une page ou une feature
- séparer global / pages / composants
- ne pas importer tout partout
- garder `assets/` lisible et modulaire

---

## 📌 Résumé ultra court
- `assets/` = sources front
- jamais exposé directement
- compilé vers `public/`
- CSS / JS propres et organisés
