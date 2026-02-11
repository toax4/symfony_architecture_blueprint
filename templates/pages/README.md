# 📁 `templates/pages/`

## 🎯 But du dossier
Ce dossier contient les **pages finales** de ton application : les templates Twig rendus directement par les Controllers.  
Chaque page correspond à un écran complet (liste, détail, création, édition…).

🧠 **Image mentale**  
> `pages/`, c’est le **monde Pokémon** :  
> chaque page est une ville, une route ou une arène complète,  
> construite à partir de briques (components), de morceaux (partials) et d’un plan (layout).

---

## ✅ Ce qu’on met ici
- les templates “écrans” :
  - `index.html.twig` (liste)
  - `show.html.twig` (détail)
  - `new.html.twig` (création)
  - `edit.html.twig` (édition)
- des dossiers par feature :
  - `battle/`, `invoice/`, `pokemon/`, `trainer/`
- de la composition :
  - `extends layouts/...`
  - `include partials/...`
  - `<x-... />` components
  - macros

👉 Une page = **composition**, pas logique métier.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ accès DB
- ❌ traitements lourds
- ❌ gros HTML réutilisable (ça va dans components/macros/partials)

👉 Les pages doivent rester **lisibles** : elles assemblent, elles ne calculent pas.

---

## 🧩 Exemple Pokémon (bonne page)

### 🎮 Cas d’usage  
> Page de détail d’une facture PokéMart.

### Page
> `templates/pages/invoice/show.html.twig`
```twig
{% extends 'layouts/app.html.twig' %}

{% block title %}Facture {{ invoice.number }}{% endblock %}

{% block content %}
  <h1>Facture {{ invoice.number }}</h1>

  <x-badge :status="invoice.status" />

  <section class="mt-4">
    <h2>Client</h2>
    <p>{{ client.firstName }} {{ client.lastName }}</p>
    <p>{{ client.address.street }}, {{ client.address.city }}</p>
  </section>

  <section class="mt-4">
    <h2>Lignes</h2>

    <table class="table">
      <thead>
        <tr>
          <th>Produit</th>
          <th>Qté</th>
          <th>PU</th>
          <th>Total</th>
        </tr>
      </thead>
      <tbody>
        {% for line in items %}
          <tr>
            <td>{{ line.name }}</td>
            <td>{{ line.quantity }}</td>
            <td>{{ line.unit_price|pokecoins }}</td>
            <td>{{ (line.quantity * line.unit_price)|pokecoins }}</td>
          </tr>
        {% endfor %}
      </tbody>
    </table>
  </section>
{% endblock %}
```

### Ce que fait cette page
- étend un layout
- affiche des données déjà préparées (Controller/Service)
- compose UI via components/filters

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{# ❌ logique “métier” dans la page #}
{% set total = 0 %}
{% for line in items %}
  {% set total = total + (line.quantity * line.unit_price) %}
{% endfor %}

{# ❌ conditions métier lourdes #}
{% if trainer.level > 50 and trainer.badges|length > 7 and ... %}
  ...
{% endif %}
```

👉 À la place :
- calculs dans un **Service** / **ViewModel**
- décision complexe dans une **Twig Function** ou un **Service** (read-only)

---

## 🧠 Règle mnémotechnique (à retenir)

> **Page = ASSEMBLAGE**

Une page :
- assemble une structure (layout)
- assemble des briques (components)
- assemble des morceaux (partials/macros)

Mais **ne fait pas le métier**.

---

## 📋 Checklist rapide (avant de valider une page)
- [ ] étend-elle un layout (`layouts/...`) ?
- [ ] utilise-t-elle components/macros/partials plutôt que dupliquer du HTML ?
- [ ] contient-elle zéro logique métier complexe ?
- [ ] les données viennent-elles du Controller/Service ?
- [ ] reste-t-elle lisible (composition) ?

Si tu coches tout → ✅ bonne page.

---

## 🧩 Bonnes pratiques d’architecture
- arbo par feature : `pages/battle`, `pages/invoice`, ...
- conventions : `index/show/new/edit`
- peu de logique Twig (boucles + affichage)
- sortir le formatage dans `TwigFilter`
- sortir les décisions d’affichage dans `TwigFunction` ou components

---

## 📌 Résumé ultra court
- `templates/pages/` = pages finales
- un dossier par feature
- composition via layouts/components/partials/macros
- pas de métier, pas de DB
