# 📁 `src/Enum/`

## 🎯 But du dossier
Ce dossier contient les **Enums PHP** de l’application.

Un Enum permet de représenter un **ensemble fini de valeurs possibles**, de façon :
- typée
- explicite
- sécurisée

👉 Il remplace avantageusement :
- les constantes dispersées
- les strings “magiques”
- les valeurs numériques opaques

🧠 **Image mentale**  
> Un Enum, c’est le **livre officiel des règles Pokémon** :  
> un type, un statut ou un état **ne peut être que dans cette liste**.

---

## ✅ Ce qu’on met ici
- des **listes fermées** de valeurs :
  - statuts
  - types
  - rôles
  - états métier
- des Enums **sans logique lourde**
- éventuellement :
  - labels
  - helpers simples

👉 Un Enum = **choix autorisés**, rien de plus.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ accès DB
- ❌ dépendance à Symfony
- ❌ comportement applicatif

👉 Si ça décide ou agit → ce n’est plus un Enum.

---

## 🧩 Exemple Pokémon (Enum simple)

### 🎮 Cas d’usage  
> Statut d’un combat.

```php
namespace App\Enum;

enum BattleStatus: string
{
    case PENDING = 'pending';
    case ONGOING = 'ongoing';
    case FINISHED = 'finished';
}
```

### Utilisation
```php
$battle->setStatus(BattleStatus::ONGOING);
```

---

## 🧩 Exemple avec helpers utiles

```php
enum PokemonType: string
{
    case FIRE = 'fire';
    case WATER = 'water';
    case GRASS = 'grass';

    public function label(): string
    {
        return match ($this) {
            self::FIRE => 'Feu',
            self::WATER => 'Eau',
            self::GRASS => 'Plante',
        };
    }
}
```

👉 Helper simple = OK  
👉 Logique métier = ❌

---

## 🧠 Pourquoi utiliser des Enums ?

### Sans Enum ❌
```php
if ($pokemon->type === 'fire') {
    ...
}
```

👉 fragile, fautes de frappe, incohérences

### Avec Enum ✅
```php
if ($pokemon->getType() === PokemonType::FIRE) {
    ...
}
```

👉 typé, sûr, lisible

---

## 🧠 Règle mnémotechnique (à retenir)

> **Enum = LISTE FERMÉE**

Si tu peux dire :
> *“Il n’y a que ces valeurs possibles”*

Alors c’est un Enum.

---

## 📋 Checklist rapide (avant de valider un Enum)
- [ ] les valeurs sont-elles finies et connues ?
- [ ] remplace-t-il des strings/constants éparpillées ?
- [ ] aucune logique métier lourde ?
- [ ] utilisé par des Entities / DTO / Services ?

Si tu coches tout → ✅ bon Enum.

---

## 🧩 Bonnes pratiques d’architecture
- un Enum par concept
- noms explicites (`BattleStatus`, pas `Status`)
- préférer des Enums typés (`string`, `int`)
- utiliser les Enums dans :
  - Entities
  - DTO
  - Validators
  - Twig (via `.value` ou helpers)

---

## 📌 Résumé ultra court
- `src/Enum/` = listes fermées
- remplace les strings magiques
- typé, sûr, lisible
- aucun comportement métier
