# 📁 `templates/macros/`

## 🎯 But du dossier
Les **Twig Macros** permettent de définir des **fonctions Twig purement HTML** réutilisables.  
Elles servent à factoriser du markup répétitif sans introduire de logique complexe ni de classe PHP.

🧠 **Image mentale**  
> Une macro Twig, c’est une **CT simple et rapide** :  
> pas de stratégie, pas de calcul lourd,  
> juste un geste précis que tu peux répéter autant que tu veux.

---

## ✅ Ce qu’on met ici
- des macros HTML réutilisables :
  - badges
  - boutons simples
  - tableaux
  - labels
- du markup paramétrable :
  - texte
  - classes CSS
  - options d’affichage
- des helpers UI **très légers**

👉 Une macro = **HTML factorisé**, rien de plus.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ accès DB
- ❌ appels à des services
- ❌ décisions complexes
- ❌ gros composants avec état

👉 Si ça commence à réfléchir → **Twig Component**.

---

## 🧩 Exemple Pokémon (bonne macro)

### 🎮 Cas d’usage  
> Afficher un badge de type Pokémon.

### Macro
> `templates/macros/_ui.html.twig`
```twig
{% macro type_badge(type) %}
  <span class="badge badge-type-{{ type|lower }}">
    {{ type }}
  </span>
{% endmacro %}
```

### Utilisation
```twig
{% import 'macros/_ui.html.twig' as ui %}

{{ ui.type_badge('Feu') }}
{{ ui.type_badge('Eau') }}
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{% macro load_invoices() %}
  {# ❌ requête DB / logique applicative #}
  {% for invoice in app.repository.invoice.findAll() %}
    ...
  {% endfor %}
{% endmacro %}
```

👉 Tout ça doit vivre ailleurs :
- **Controller**
- **Service**
- **Twig Component**

---

## 🧠 Règle mnémotechnique (à retenir)

> **Macro = COPIER / COLLER INTELLIGENT**

Si tu fais souvent :
- le même HTML
- avec de petites variations

→ macro.

---

## 📋 Checklist rapide (avant de valider une macro)
- [ ] contient-elle uniquement du HTML/Twig simple ?
- [ ] aucune logique métier ?
- [ ] pas de dépendance au contexte global (`app.*`) ?
- [ ] facilement lisible et réutilisable ?
- [ ] mieux qu’un simple include ?

Si tu coches tout → ✅ bonne macro.

---

## 🧩 Bonnes pratiques d’architecture
- préfixer les fichiers par `_` : `_ui.html.twig`, `_format.html.twig`
- regrouper les macros par thème (ui, tables, format)
- importer explicitement les macros dans les templates
- garder les macros simples et courtes
- migrer vers un Twig Component si ça grossit

---

## 📌 Résumé ultra court
- Macro = **HTML réutilisable**
- pas de PHP, pas de logique métier
- simple, rapide
- parfaite pour factoriser du markup
