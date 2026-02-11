# 📁 `src/Twig/Filter/`

## 🎯 But du dossier
Les **Twig Filters** permettent de transformer une valeur pour l’affichage dans Twig, via `|`.  
Ils rendent les templates plus lisibles en sortant le formatage du template.

🧠 **Image mentale**  
> Un Twig Filter, c’est une **CT (Capacité Technique) simple** :  
> tu l’appliques à une valeur, et elle ressort “améliorée” pour l’affichage.

---

## ✅ Ce qu’on met ici
- du **formatage** :
  - prix / monnaie
  - dates
  - statuts → labels
  - masquage email/téléphone
- des transformations simples, déterministes

👉 Un Filter = **valeur → valeur affichable**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ accès DB
- ❌ effets de bord
- ❌ calculs lourds

---

## 🧩 Exemple Pokémon (bon Twig Filter)

### 🎮 Cas d’usage  
> Afficher un montant en PokéCoins : `21480 ₽`.

### Filter
```php
namespace App\Twig\Filter;

use Symfony\Component\DependencyInjection\Attribute\AsTwigFilter;

final class MoneyFilter
{
    #[AsTwigFilter('pokecoins')]
    public function format(int $amount): string
    {
        return number_format($amount, 0, ',', ' ') . ' ₽';
    }
}
```

### Utilisation
```twig
Total : {{ invoice.total|pokecoins }}
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
#[AsTwigFilter('invoice_total')]
public function computeTotal(Invoice $invoice): int
{
    // ❌ calcul métier dans un filter
    return $this->invoiceService->computeTotal($invoice);
}
```

👉 À la place :
- calcul total dans un **Service**
- puis afficher avec un filter de formatage

---

## 🧠 Règle mnémotechnique (à retenir)

> **Filter = FORMATAGE**

Si tu te dis “je veux que ça s’affiche mieux” → Filter.

---

## 📋 Checklist rapide (avant de valider un Twig Filter)
- [ ] transforme-t-il une valeur en sortie ?
- [ ] déterministe et simple ?
- [ ] pas de DB, pas de métier, pas d’effet de bord ?
- [ ] nom court et clair (`pokecoins`, `mask_email`, `status_label`) ?

Si tu coches tout → ✅ bon Twig Filter.

---

## 🧩 Bonnes pratiques d’architecture
- un Filter = une transformation
- noms simples, orientés affichage
- garder les filters rapides
- tester les filters (unit) si logique non triviale

---

## 📌 Résumé ultra court
- Twig Filter = `valeur|format`
- formatage UI
- simple, rapide, déterministe
