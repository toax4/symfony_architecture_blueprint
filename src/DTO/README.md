# 📁 `src/DTO/`

## 🎯 But du dossier
Ce dossier contient les **DTO (Data Transfer Objects)** : des objets qui transportent des données
entre couches (HTTP → Service, API → Service, Command → Service…), **sans être des Entities**.

Ils servent à :
- structurer et typer des données (au lieu d’utiliser des tableaux)
- éviter de manipuler directement les Entities depuis l’extérieur
- rendre la validation plus claire

🧠 **Image mentale**  
> Un DTO, c’est une **fiche d’inscription à la Ligue Pokémon** :  
> tu remplis des champs (nom, âge, équipe…),  
> mais ce n’est pas encore un “dresseur enregistré en base”.

---

## ✅ Ce qu’on met ici
- des objets “input/output” :
  - `CreatePokemonDTO`
  - `UpdateTrainerDTO`
  - `CreateInvoiceDTO`
- uniquement des données + validation éventuelle (via constraints)
- des DTO immuables (souvent `readonly`) quand c’est possible
- des DTO séparés par intention (create, update, search)

👉 DTO = **données structurées**, pas logique métier.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ mapping Doctrine (`#[ORM\...]`)
- ❌ accès DB
- ❌ logique métier complexe
- ❌ dépendances HTTP (Request, Session…)
- ❌ méthodes “service-like”

👉 Si ça doit être persisté → Entity.  
👉 Si ça décide/agit → Service.

---

## 🧩 Exemple Pokémon (DTO d’entrée + validation)

### 🎮 Cas d’usage  
> Créer un Pokémon via formulaire/API.

```php
namespace App\DTO;

use Symfony\Component\Validator\Constraints as Assert;

final class CreatePokemonDTO
{
    public function __construct(
        #[Assert\NotBlank]
        #[Assert\Length(min: 2, max: 30)]
        public readonly string $name,

        #[Assert\NotBlank]
        #[Assert\Choice(choices: ['fire', 'water', 'grass'])]
        public readonly string $type,

        #[Assert\Positive]
        #[Assert\LessThanOrEqual(100)]
        public readonly int $level,
    ) {}
}
```

---

## 🔄 Où vit la logique de transformation DTO → Entity ?

👉 Dans un **Service** (ou une Factory métier si tu en fais une), pas dans le DTO.

Ex :
```php
$pokemon = $pokemonCreator->createFromDto($dto, $trainer);
```

---

## 🧩 Exemple Pokémon (DTO de sortie / vue API)

### 🎮 Cas d’usage  
> Exposer un Pokémon à l’API sans tout révéler (ex: pas d’ID interne).

```php
namespace App\DTO;

final class PokemonViewDTO
{
    public function __construct(
        public readonly string $publicId,
        public readonly string $name,
        public readonly string $type,
        public readonly int $level,
    ) {}
}
```

👉 Tu peux ensuite :
- le sérialiser en JSON
- ou le passer à Twig

---

## 🧠 DTO vs Entity (différence clé)

| Entity | DTO |
|------|-----|
| persistance DB | transport de données |
| relations Doctrine | typage simple |
| invariants métier | validation “input” |
| durée de vie longue | durée de vie courte |
| `Pokemon` | `CreatePokemonDTO` |

---

## 🧠 Règle mnémotechnique (à retenir)

> **DTO = DONNÉES QUI CIRCULENT**  
> **Entity = DONNÉES QUI RESTENT**

---

## 📋 Checklist rapide (avant de valider un DTO)
- [ ] correspond-il à une intention (create/update/search/view) ?
- [ ] contient-il uniquement des données ?
- [ ] est-il typé et simple ?
- [ ] sans Doctrine / sans DB ?
- [ ] la transformation est-elle faite ailleurs (Service) ?

Si tu coches tout → ✅ bon DTO.

---

## 🧩 Bonnes pratiques d’architecture
- un DTO par intention
- préférer immuable (`readonly`) quand possible
- validation via `Assert` directement sur le DTO
- éviter les DTO “géants”
- regrouper par domaine si ça grossit :
  - `DTO/Battle/`
  - `DTO/Invoice/`

---

## 📌 Résumé ultra court
- `src/DTO/` = objets de transport
- typés, clairs, validables
- pas d’ORM, pas de logique métier
- facilitent les API/forms propres
