# 📁 `src/Serializer/`

## 🎯 But du dossier
Ce dossier contient le code lié au **Serializer Symfony** : tout ce qui transforme des objets PHP en :
- **JSON** (API)
- **array**
- parfois **XML**
… et inversement (dénormalisation), selon les besoins.

👉 C’est l’équivalent Symfony de :
- **Laravel JsonResource** (surtout)
- + une partie de “transformers” / normalizers plus avancés

🧠 **Image mentale**  
> Le Serializer, c’est le **Pokédex** :  
> il prend un Pokémon réel (Entity) et le décrit dans un format compréhensible pour l’extérieur (JSON),
> sans dévoiler des infos inutiles (id interne, secrets…).

---

## ✅ Ce qu’on met ici
- des **Normalizers** (et parfois Denormalizers) :
  - transformer un objet → tableau/JSON
  - contrôler les champs exposés
- des classes “présentation API” :
  - mapping Entity → structure JSON stable
- éventuellement :
  - logique de formatage liée au JSON (URLs, labels, flags)
  - gestion de contexte (groups, versioning léger)

👉 `Serializer/` = **contrôle du contrat JSON**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier (calculs métiers lourds)
- ❌ accès DB
- ❌ orchestration (mail, PDF…)
- ❌ validation (plutôt `Validator/` / DTO)

👉 Le Serializer décrit, il ne décide pas du métier.

---

## 🧩 Deux approches courantes en Symfony

### 1) 🟢 Serializer Groups (le plus simple)
Tu ajoutes des groupes sur tes Entities/DTO, et Symfony expose selon le groupe demandé.

**Ex Pokémon**
```php
use Symfony\Component\Serializer\Annotation\Groups;

class Pokemon
{
    #[Groups(['pokemon:read'])]
    private string $name;

    #[Groups(['pokemon:read'])]
    private int $level;

    // ❌ pas de groupe => pas exposé
    private int $internalId;
}
```

Controller API :
```php
return $this->json($pokemon, context: ['groups' => ['pokemon:read']]);
```

✅ rapide, pratique  
⚠️ attention : si tu exposes trop tes Entities, ça peut devenir fragile

---

### 2) 🔵 Normalizer dédié (plus propre quand l’API grossit)
Tu écris un Normalizer qui contrôle exactement la forme JSON.

📁 `src/Serializer/PokemonNormalizer.php`
```php
namespace App\Serializer;

use App\Entity\Pokemon;
use Symfony\Component\Serializer\Normalizer\ContextAwareNormalizerInterface;

final class PokemonNormalizer implements ContextAwareNormalizerInterface
{
    public function supportsNormalization(mixed $data, string $format = null, array $context = []): bool
    {
        return $data instanceof Pokemon && ($context['api'] ?? false) === true;
    }

    public function normalize(mixed $object, string $format = null, array $context = []): array
    {
        /** @var Pokemon $object */
        return [
            'public_id' => $object->getPublicId(),
            'name' => $object->getName(),
            'type' => $object->getType()->value,
            'level' => $object->getLevel(),
            'is_fainted' => $object->isFainted(),
        ];
    }
}
```

Controller API :
```php
return $this->json($pokemon, context: ['api' => true]);
```

✅ contrat JSON stable, maîtrisé  
✅ pas de fuite de champs internes  
✅ très testable

---

## 🧩 Exemple Pokémon (pourquoi c’est utile)

### Sans Serializer (risque)
- tu exposes l’Entity brute
- tu leaks des champs (id interne, audit, relations…)
- ton JSON change quand ton modèle change

### Avec Serializer (propre)
- JSON stable (contrat API)
- contrôle de ce que tu exposes
- tu peux versionner / adapter progressivement

---

## 🧠 Règle mnémotechnique (à retenir)

> **Serializer = CONTRAT AVEC L’EXTÉRIEUR**

Si tu changes ton JSON “au hasard”, tu casses le front, les apps mobiles, les intégrations.

---

## 📋 Checklist rapide (avant de valider du code Serializer)
- [ ] est-ce que j’expose uniquement ce qui est nécessaire ?
- [ ] est-ce stable pour le front ?
- [ ] est-ce découplé de la DB (pas de requêtes) ?
- [ ] est-ce testable (normalize = entrée/sortie) ?
- [ ] ai-je évité d’exposer l’Entity brute si l’API grossit ?

Si tu coches tout → ✅ bon Serializer.

---

## 🧩 Bonnes pratiques d’architecture
- commencer avec **Groups** si l’API est petite
- passer sur **Normalizers** quand :
  - le JSON devient un vrai contrat
  - tu veux éviter de coupler l’API à l’Entity
- éviter d’inclure des relations profondes (risque N+1 + payload énorme)
- pour les listes : préférer des DTO/ReadModels ou Normalizers adaptés

---

## 📌 Résumé ultra court
- `src/Serializer/` = contrôle de la forme JSON
- équivalent de JsonResource (Laravel)
- Groups = simple
- Normalizer = plus robuste quand ça grandit
