# 📁 `templates/components/`

## 🎯 But du dossier
Ce dossier contient les **templates Twig associés aux Twig Components** (`<x-... />`).  
Chaque fichier ici correspond généralement à **un composant UI réutilisable** (bouton, badge, carte…).

🧠 **Image mentale**  
> `templates/components/`, c’est le **PC de stockage Pokémon** :  
> tu y ranges tes “blocs” prêts à l’emploi,  
> et tu les sors quand tu en as besoin dans tes pages.

---

## ✅ Ce qu’on met ici
- les fichiers Twig des composants (ex: `Button.html.twig`, `BattleStatusBadge.html.twig`)
- du HTML + classes CSS pour la présentation
- l’utilisation des props exposées par la classe PHP du component
- des slots simples (contenu passé à l’intérieur du composant), si tu les utilises

👉 Ce dossier = **la partie “vue”** des composants.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ requêtes DB
- ❌ calculs complexes
- ❌ gros blocs de page “non réutilisables”

👉 Si c’est spécifique à une page, ça va dans `templates/pages/...`.

---

## 🧩 Exemple Pokémon (bon composant)

### 🎮 Cas d’usage  
> Un bouton “Attaquer” réutilisable partout.

### Classe PHP (rappel)
> `src/Twig/Component/Button.php`
```php
namespace App\Twig\Component;

use Symfony\UX\TwigComponent\Attribute\AsTwigComponent;

#[AsTwigComponent]
final class Button
{
    public string $label;
    public bool $disabled = false;
}
```

### Template
> `templates/components/Button.html.twig`
```twig
<button class="btn btn-primary" {% if disabled %}disabled{% endif %}>
  {{ label }}
</button>
```

### Utilisation
```twig
<x-button label="Attaquer" :disabled="not can_attack(trainer)" />
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{# ❌ gros bout de page non réutilisable #}
<div class="page">
  <h1>Facture PokéMart</h1>
  ...
</div>
```

👉 Ça doit vivre dans :
- `templates/pages/invoice/...`

---

## 🧠 Règle mnémotechnique (à retenir)

> **components/ = BRIQUES UI**

Si tu peux le réutiliser dans plusieurs pages → component.  
Si c’est unique à une page → page.

---

## 📋 Checklist rapide (avant de valider un template de component)
- [ ] le composant est-il réutilisable ?
- [ ] le fichier correspond-il à 1 component (nom clair) ?
- [ ] aucune logique métier dedans ?
- [ ] props utilisées directement, sans bidouilles ?
- [ ] le HTML/CSS est propre et autonome ?

Si tu coches tout → ✅ bon template de component.

---

## 🧩 Bonnes pratiques d’architecture
- un fichier = un composant
- nom en PascalCase : `Button.html.twig`, `BattleStatusBadge.html.twig`
- ne pas dépendre du contexte global (éviter `app.*` si possible)
- privilégier les props explicites
- documenter les props importantes en commentaire en haut du fichier si besoin

---

## 📌 Résumé ultra court
- `templates/components/` = templates des Twig Components
- briques UI réutilisables
- pas de logique métier
- props explicites
