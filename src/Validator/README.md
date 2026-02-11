# 📁 `src/Validator/`

## 🎯 But du dossier
Les **Validators** permettent de vérifier que des données respectent des **règles métier ou techniques**  
avant d’être utilisées (formulaire, API, commande, service…).

Ils garantissent que l’application ne travaille **que sur des données valides**.

🧠 **Image mentale**  
> Un Validator, c’est un **Agent de contrôle à l’entrée d’une arène** :  
> il vérifie que tout est conforme avant de laisser passer le combat.

---

## ✅ Ce qu’on met ici
- des **validators custom** liés aux contraintes Symfony
- du code qui :
  - valide une valeur ou un objet
  - ajoute des violations explicites
- des règles métier **de validation**, pas d’action

👉 Un Validator = **“est-ce que c’est valide ?”**

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier applicative (actions, transitions)
- ❌ write DB (persist / flush)
- ❌ appels à des services lourds
- ❌ logique HTTP

👉 Un Validator **bloque**, il ne corrige pas.

---

## 🧩 Exemple Pokémon (bon Validator)

### 🎮 Cas d’usage  
> Un dresseur ne peut pas avoir plus de 6 Pokémon dans son équipe.

### Validator
```php
namespace App\Validator;

use Symfony\Component\Validator\Constraint;
use Symfony\Component\Validator\ConstraintValidator;

final class TeamSizeValidator extends ConstraintValidator
{
    public function validate(mixed $value, Constraint $constraint): void
    {
        if ($value === null) {
            return;
        }

        if (count($value) > 6) {
            $this->context
                ->buildViolation('Une équipe ne peut pas dépasser 6 Pokémon.')
                ->addViolation();
        }
    }
}
```

### Ce que fait ce Validator
- reçoit une valeur (ou un objet)
- vérifie une règle claire
- ajoute une violation si besoin
- n’a aucun effet de bord

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function validate(mixed $value, Constraint $constraint): void
{
    // ❌ logique métier
    $this->trainerService->removeExtraPokemons($value);

    // ❌ write DB
    $this->entityManager->flush();
}
```

👉 Tout ça doit vivre ailleurs :
- **Service**
- **Command**
- **MessageHandler**

---

## 🧠 Règle mnémotechnique (à retenir)

> **Validator = GARDE-FOU**

Il :
- vérifie
- bloque si invalide

Mais **n’exécute aucune action**.

---

## 📋 Checklist rapide (avant de valider un Validator)
- [ ] valide-t-il une règle claire et isolée ?
- [ ] ajoute-t-il une violation explicite ?
- [ ] aucun effet de bord ?
- [ ] pas de DB write ?
- [ ] pas de logique applicative ?

Si tu coches tout → ✅ bon Validator.

---

## 🧩 Bonnes pratiques d’architecture
- un Validator = **une règle**
- messages d’erreur explicites et compréhensibles
- réutilisable (form, API, service)
- tester les validators unitairement

---

## 📌 Résumé ultra court
- Validator = **vérification**
- pas d’action
- pas d’effet de bord
- protège le métier
