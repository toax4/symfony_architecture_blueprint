# 📁 `templates/layouts/`

## 🎯 But du dossier
Ce dossier contient les **layouts** : des “squelettes” de pages Twig.  
Un layout définit la structure globale (header, menu, footer, zones de contenu) et expose des `block` que les pages viennent remplir.

🧠 **Image mentale**  
> Un layout, c’est la **Carte de la Région Pokémon** :  
> elle fixe la structure (villes, routes, arènes),  
> puis chaque page est une “étape” qui remplit le contenu.

---

## ✅ Ce qu’on met ici
- des layouts réutilisables :
  - `app.html.twig` : layout principal (menu + header + flash)
  - `auth.html.twig` : pages login/register (simple)
  - `pdf.html.twig` : documents (marges A4, styles print)
- des `block` bien définis :
  - `title`, `body`, `content`, `stylesheets`, `javascripts`
- des includes structurels :
  - menu / header / footer / flash (via `partials/`)

👉 Un layout = **structure**, pas contenu métier.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ contenu de pages spécifiques (facture #123, arène #2…)
- ❌ logique métier
- ❌ gros composants spécifiques
- ❌ requêtes DB

👉 Si c’est une page précise → `templates/pages/...`.

---

## 🧩 Exemple Pokémon (bon layout)

### 🎮 Cas d’usage  
> Layout principal “PokéMart” pour le back-office.

### Layout
> `templates/layouts/app.html.twig`
```twig
{% extends 'base.html.twig' %}

{% block body %}
  {% include 'partials/_header.html.twig' %}
  {% include 'partials/_menu.html.twig' %}
  {% include 'partials/_flash.html.twig' %}

  <main class="container">
    {% block content %}{% endblock %}
  </main>

  {% include 'partials/_footer.html.twig' %}
{% endblock %}
```

### Utilisation dans une page
```twig
{% extends 'layouts/app.html.twig' %}

{% block title %}Arène de Jadielle{% endblock %}

{% block content %}
  <h1>Combat !</h1>
{% endblock %}
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{# ❌ layout qui contient du contenu métier #}
<h1>Facture PM-2026-000154</h1>
<p>Client: Sacha</p>
...
```

👉 Ça doit vivre dans :
- `templates/pages/invoice/...`

---

## 🧠 Règle mnémotechnique (à retenir)

> **Layout = STRUCTURE**  
> **Page = CONTENU**

Si tu peux réutiliser la structure dans 20 pages → layout.  
Si c’est une page précise → page.

---

## 📋 Checklist rapide (avant de valider un layout)
- [ ] contient-il uniquement la structure globale ?
- [ ] expose-t-il des `block` clairs ?
- [ ] réutilise-t-il des `partials/` (menu/header) ?
- [ ] aucun contenu métier spécifique ?
- [ ] facile à lire et à étendre ?

Si tu coches tout → ✅ bon layout.

---

## 🧩 Bonnes pratiques d’architecture
- 1 layout = 1 contexte (app/auth/pdf)
- noms explicites : `app.html.twig`, `auth.html.twig`, `pdf.html.twig`
- limiter les `block` au strict nécessaire
- mettre les morceaux réutilisables dans `partials/`
- garder le layout stable (éviter de le modifier trop souvent)

---

## 📌 Résumé ultra court
- `templates/layouts/` = squelettes de pages
- structure globale + blocks
- pas de contenu métier
- réutilisable partout
