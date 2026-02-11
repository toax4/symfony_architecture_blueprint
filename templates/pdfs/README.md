# 📁 `templates/pdfs/`

## 🎯 But du dossier
Ce dossier contient les **templates Twig destinés à la génération de PDF**  
(factures, certificats, bons de commande, rapports…).

Ces templates sont pensés pour être :
- rendus en HTML
- puis convertis en PDF (Browsershot, Puppeteer, wkhtmltopdf, etc.)

🧠 **Image mentale**  
> `templates/pdfs/`, c’est l’**imprimerie officielle de la Ligue Pokémon** :  
> des documents propres, normés, prêts à être archivés ou envoyés.

---

## ✅ Ce qu’on met ici
- des templates Twig **spécifiques au PDF**
- des documents “officiels” :
  - factures
  - certificats
  - bons de livraison
  - rapports
- du HTML structuré pour le print :
  - header / footer répétés
  - zones bien définies
- du CSS **PDF-safe** (print-friendly)

👉 Un template PDF = **document**, pas page web.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ templates web classiques
- ❌ JS interactif
- ❌ CSS moderne non supporté (grid complexe, animations)
- ❌ logique métier

👉 Le PDF doit être **stable, reproductible et lisible**.

---

## 🧩 Exemple Pokémon (bon PDF)

### 🎮 Cas d’usage  
> Générer une facture PokéMart multi-pages.

### Template
> `templates/pdfs/invoice.html.twig`
```twig
{% extends 'layouts/pdf.html.twig' %}

{% block content %}
  <h1>Facture {{ invoice.number }}</h1>

  <section>
    <strong>Client :</strong> {{ client.firstName }} {{ client.lastName }}<br>
    {{ client.address.street }} – {{ client.address.city }}
  </section>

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
{% endblock %}
```

---

## 🧠 Spécificités importantes des PDFs

### 📄 Pagination
- utiliser `page-break-before / after`
- éviter le `flex` pour les zones critiques
- préférer `table`, `block`, `position: fixed`

### 🖨️ Header / Footer répétés
- souvent gérés dans le `layout/pdf.html.twig`
- `position: fixed; top: 0 / bottom: 0`
- contenu statique ou peu variable

### 🎨 CSS PDF-safe
- tailles fixes (mm, cm)
- marges explicites
- pas de JS

---

## 🧠 Règle mnémotechnique (à retenir)

> **PDF = DOCUMENT OFFICIEL**

Il doit :
- s’imprimer correctement
- rester identique dans le temps
- être lisible sans contexte web

---

## 📋 Checklist rapide (avant de valider un template PDF)
- [ ] étend-il un layout PDF (`layouts/pdf.html.twig`) ?
- [ ] CSS print-friendly uniquement ?
- [ ] header/footer gérés proprement ?
- [ ] aucune logique métier ?
- [ ] rendu identique sur plusieurs pages ?

Si tu coches tout → ✅ bon template PDF.

---

## 🧩 Bonnes pratiques d’architecture
- 1 template = 1 type de document
- noms explicites : `invoice.html.twig`, `certificate.html.twig`
- utiliser un layout dédié (`layouts/pdf.html.twig`)
- tester via une route “dev only” pour preview
- réutiliser les Twig Filters de formatage

---

## 📌 Résumé ultra court
- `templates/pdfs/` = documents PDF
- HTML + CSS print-friendly
- layout dédié
- stable, lisible, archivable
