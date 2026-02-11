# 📁 `src/Validator/Constraint/`

## 🎯 But du dossier
Les **Constraints** définissent les **règles de validation déclaratives**  
qui seront appliquées par les Validators.

Elles servent de **pont** entre les données (Entity, DTO, Form…) et la logique de validation.

🧠 **Image mentale**  
> Une Constraint, c’est le **badge d’arène affiché** :  
> elle annonce la règle,  
> le Validator vérifie si tu la respectes.

---

## ✅ Ce qu’on met ici
- des classes de **Constraint Symfony**
- la définition :
  - du message d’erreur
  - des options éventuelles
  - de la cible (propriété, classe)
- aucune logique de validation

👉 Une Constraint = **“quelle règle ?”**

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique de validation
- ❌ accès DB
- ❌ appels à des services
- ❌ calculs

👉 La Constraint **déclare**, elle ne vérifie pas.

---

## 🧩 Exemple Pokémon (bonne Constraint)

### 🎮 Cas d’usage  
> Limiter la taille d’une équipe Pokémon.

### Constraint
```php
namespace App\Validator\Constraint;

use Symfony\Component\Validator\Constraint;

#[\Attribute]
final class TeamSize extends Constraint
{
    public string $message = 'Une équipe ne peut pas dépasser {{ limit }} Pokémon.';

    public int $limit = 6;

    public function validatedBy(): string
    {
        return TeamSizeValidator::class;
    }
}
```

### Utilisation
```php
#[TeamSize]
private array $team;
```

### Ce que fait cette Constraint
- déclare la règle
- expose un message clair
- référence le Validator associé

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
#[\Attribute]
final class TeamSize extends Constraint
{
    public function validate(): void
    {
        // ❌ la validation ne se fait PAS ici
    }
}
```

---

## 🧠 Règle mnémotechnique (à retenir)

> **Constraint = RÈGLE AFFICHÉE**  
> **Validator = CONTRÔLE EFFECTUÉ**

---

## 📋 Checklist rapide (avant de valider une Constraint)
- [ ] contient-elle uniquement de la configuration ?
- [ ] référence-t-elle le bon Validator ?
- [ ] message clair et compréhensible ?
- [ ] aucune logique dedans ?

Si tu coches tout → ✅ bonne Constraint.

---

## 🧩 Bonnes pratiques d’architecture
- une Constraint = une règle métier de validation
- nom explicite : `TeamSize`, `ValidInvoiceState`
- utiliser les attributs PHP
- réutilisable sur DTO, Entity, Form

---

## 📌 Résumé ultra court
- Constraint = **déclaration**
- Validator = **exécution**
- séparation claire des rôles
