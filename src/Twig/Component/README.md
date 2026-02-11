# 📁 `src/Twig/Component/`

## 🎯 But du dossier
Les **Twig Components** permettent de créer des composants de vue **réutilisables**, proches de React :  
tu les appelles dans Twig avec `<x-... />` et ils encapsulent un template + (souvent) une classe PHP.

Ils servent à structurer le front Twig avec des blocs UI cohérents (boutons, badges, cartes, tableaux…).

🧠 **Image mentale**  
> Un Twig Component, c’est un **Pokémon dans ton équipe** :  
> il a un rôle clair (tank, support, DPS),  
> et tu le réutilises dans plein de combats sans réécrire sa logique.

---

## ✅ Ce qu’on met ici
- des classes de composants (props + logique d’affichage)
- des “computed props” (getters) utiles à la vue
- des composants UI réutilisables :
  - `Button`, `Badge`, `Card`, `Alert`
  - `InvoiceSummary`, `BattleStatusBadge`

👉 Un Component = **UI + props**, pas du métier.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ accès DB (requêtes)
- ❌ write DB / transactions
- ❌ logique HTTP

👉 Un Component peut appeler un service **read-only** si besoin, mais il doit rester léger.

---

## 🧩 Exemple Pokémon (bon Twig Component)

### 🎮 Cas d’usage  
> Afficher un badge de statut de combat.

### Classe PHP
```php
namespace App\Twig\Component;

use Symfony\UX\TwigComponent\Attribute\AsTwigComponent;

#[AsTwigComponent]
final class BattleStatusBadge
{
    public string $status;

    public function getLabel(): string
    {
        return match ($this->status) {
            'won' => 'Victoire',
            'lost' => 'Défaite',
            default => 'Inconnu',
        };
    }

    public function getCssClass(): string
    {
        return match ($this->status) {
            'won' => 'badge-success',
            'lost' => 'badge-danger',
            default => 'badge-secondary',
        };
    }
}
```

### Template Twig associé
> `templates/components/BattleStatusBadge.html.twig`
```twig
<span class="badge {{ cssClass }}">
  {{ label }}
</span>
```

### Utilisation
```twig
<x-battle-status-badge :status="battle.status" />
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
#[AsTwigComponent]
final class InvoiceComponent
{
    public function __construct(private EntityManagerInterface $em) {}

    public function getInvoices(): array
    {
        // ❌ DB dans un component (souvent une mauvaise idée)
        return $this->em->getRepository(Invoice::class)->findAll();
    }
}
```

👉 À la place :
- charger les données dans un **Controller/Service**
- passer l’objet au component via props

---

## 🧠 Règle mnémotechnique (à retenir)

> **Twig Component = UI RÉUTILISABLE**

Il :
- reçoit des props
- prépare l’affichage
- rend un template

Mais **ne fait pas le métier**.

---

## 📋 Checklist rapide (avant de valider un Twig Component)
- [ ] est-il réutilisable ?
- [ ] reçoit-il ses données via props ?
- [ ] contient-il uniquement de la logique d’affichage ?
- [ ] pas de DB write / logique métier ?
- [ ] template associé clair dans `templates/components/` ?

Si tu coches tout → ✅ bon Twig Component.

---

## 🧩 Bonnes pratiques d’architecture
- 1 component = 1 responsabilité UI
- noms explicites : `BattleStatusBadge`, `InvoiceSummary`
- props simples et clairs
- logique d’affichage uniquement (mapping status → label/css)
- préférer Components plutôt que macros quand ça devient complexe

---

## 📌 Résumé ultra court
- Twig Component = composant “React-like”
- props + template
- réutilisable
- logique d’affichage seulement
