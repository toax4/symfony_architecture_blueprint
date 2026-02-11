# 📁 `src/Twig/Function/`

## 🎯 But du dossier
Les **Twig Functions** exposent des helpers PHP à Twig, utilisables comme des fonctions : `foo(...)`.  
Elles servent à améliorer la lisibilité des templates pour des petits calculs ou décisions d’affichage.

🧠 **Image mentale**  
> Une Twig Function, c’est une **attaque contextuelle** :  
> elle dépend souvent de plusieurs paramètres,  
> et te donne une réponse rapide pour décider quoi afficher.

---

## ✅ Ce qu’on met ici
- des helpers d’affichage :
  - `can_attack(trainer)`
  - `battle_status(battle)`
  - `is_active_route('battle_show')`
- des petits calculs ou décisions simples
- éventuellement des appels **read-only** à un service léger

👉 Une Function = **un helper lisible dans Twig**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ accès DB lourd
- ❌ write DB / side effects
- ❌ traitement long

---

## 🧩 Exemple Pokémon (bonne Twig Function)

### 🎮 Cas d’usage  
> Savoir si le dresseur peut attaquer (pour activer/désactiver un bouton).

### Function
```php
namespace App\Twig\Function;

use App\Entity\Trainer;
use Symfony\Component\DependencyInjection\Attribute\AsTwigFunction;

final class BattleFunction
{
    #[AsTwigFunction('can_attack')]
    public function canAttack(Trainer $trainer): bool
    {
        return $trainer->canAttack();
    }
}
```

### Utilisation
```twig
<x-button label="Attaquer" :disabled="not can_attack(trainer)" />
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
#[AsTwigFunction('load_invoices')]
public function loadInvoices(): array
{
    // ❌ requête DB dans une function
    return $this->invoiceRepository->findAll();
}
```

👉 À la place :
- charger les données dans le Controller/Service
- passer à la vue

---

## 🧠 Règle mnémotechnique (à retenir)

> **Function = DÉCISION D’AFFICHAGE**

Si tu te dis :
- “j’ai besoin d’une condition lisible dans Twig”
→ Function.

---

## 📋 Checklist rapide (avant de valider une Twig Function)
- [ ] rend-elle le template plus lisible ?
- [ ] est-elle simple et rapide ?
- [ ] pas de DB write / side effects ?
- [ ] pas de métier lourd ?
- [ ] nom clair (`can_attack`, `is_active_route`) ?

Si tu coches tout → ✅ bonne Twig Function.

---

## 🧩 Bonnes pratiques d’architecture
- une Function = un helper Twig
- garder les fonctions “read-only”
- préférer un Service si ça grossit
- tester si logique non triviale

---

## 📌 Résumé ultra court
- Twig Function = `helper(...)`
- décisions d’affichage / petits calculs
- simple, rapide, sans effet de bord
