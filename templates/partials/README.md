# 📁 `templates/partials/`

## 🎯 But du dossier
Ce dossier contient les **partials Twig** : des morceaux de templates **structurels**  
réutilisés dans plusieurs pages et layouts (header, menu, footer, flash…).

Les partials servent à **éviter la duplication** de HTML commun.

🧠 **Image mentale**  
> Les partials, ce sont les **bâtiments standards** des villes Pokémon :  
> le Centre Pokémon, la Boutique, l’Arène…  
> tu les retrouves partout, toujours identiques.

---

## ✅ Ce qu’on met ici
- des morceaux de layout réutilisables :
  - header
  - menu / sidebar
  - footer
  - messages flash
- du HTML structurel partagé
- des includes simples

👉 Un partial = **un morceau commun**, pas une page complète.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ pages complètes
- ❌ composants UI complexes (préférer Twig Components)
- ❌ requêtes DB

👉 Si le bloc devient complexe ou paramétrable → **Twig Component**.

---

## 🧩 Exemple Pokémon (bon partial)

### 🎮 Cas d’usage  
> Afficher le menu principal PokéMart.

### Partial
> `templates/partials/_menu.html.twig`
```twig
<nav class="menu">
  <ul>
    <li><a href="{{ path('dashboard') }}">Accueil</a></li>
    <li><a href="{{ path('battle_index') }}">Combats</a></li>
    <li><a href="{{ path('invoice_index') }}">Factures</a></li>
  </ul>
</nav>
```

### Utilisation
```twig
{% include 'partials/_menu.html.twig' %}
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{# ❌ partial trop intelligent #}
{% if app.user and app.user.hasRole('ADMIN') and app.user.level > 50 %}
  ...
{% endif %}
```

👉 À la place :
- logique d’autorisation dans un **Voter**
- décision d’affichage dans une **Twig Function**
- ou passer des variables explicites depuis le layout/page

---

## 🧠 Règle mnémotechnique (à retenir)

> **Partial = MORCEAU DE STRUCTURE**

Si c’est :
- commun
- simple
- peu ou pas paramétrable

→ partial.

---

## 📋 Checklist rapide (avant de valider un partial)
- [ ] est-il utilisé dans plusieurs pages/layouts ?
- [ ] contient-il uniquement du HTML structurel ?
- [ ] pas de logique métier ?
- [ ] pas de dépendance forte au contexte global ?
- [ ] nom clair avec `_` ?

Si tu coches tout → ✅ bon partial.

---

## 🧩 Bonnes pratiques d’architecture
- préfixer par `_` : `_header.html.twig`, `_menu.html.twig`
- un partial = un rôle clair
- inclure depuis les layouts, pas depuis les services
- garder les partials simples
- migrer vers un Twig Component si besoin de props

---

## 📌 Résumé ultra court
- `templates/partials/` = morceaux partagés
- structure commune
- simples et réutilisables
- pas de métier, pas de DB
