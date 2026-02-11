# 📁 `src/Security/Voter/`

## 🎯 But du dossier
Ce dossier contient les **Voters Symfony**.

Un Voter décide si un utilisateur **a le droit ou non** d’effectuer une **action précise**
sur un **objet précis**.

👉 Ce n’est **pas** de l’authentification  
👉 C’est de l’**autorisation fine**

🧠 **Image mentale**  
> Un Voter, c’est le **champion d’arène Pokémon** :  
> il regarde le dresseur, regarde la situation,  
> et décide si le combat est autorisé.

---

## ✅ Ce qu’on met ici
- des règles d’autorisation métier :
  - combattre une arène
  - modifier une facture
  - accéder à une ressource
- des décisions **oui / non**
- du code lisible et testable

👉 Un Voter = **une question claire**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier principale
- ❌ accès DB lourds
- ❌ logique d’authentification
- ❌ gestion HTTP

👉 Le Voter décide, il n’agit pas.

---

## 🧩 Exemple Pokémon (bon Voter)

### 🎮 Cas d’usage  
> Un dresseur peut-il combattre une arène ?

```php
namespace App\Security\Voter;

use App\Entity\Gym;
use App\Entity\Trainer;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Authorization\Voter\Voter;

final class GymVoter extends Voter
{
    public const FIGHT = 'FIGHT';

    protected function supports(string $attribute, mixed $subject): bool
    {
        return $attribute === self::FIGHT && $subject instanceof Gym;
    }

    protected function voteOnAttribute(
        string $attribute,
        mixed $subject,
        TokenInterface $token
    ): bool {
        $trainer = $token->getUser();

        if (!$trainer instanceof Trainer) {
            return false;
        }

        return $trainer->getLevel() >= $subject->getRequiredLevel();
    }
}
```

---

## 🔄 Comment utiliser un Voter

### Dans un Controller
```php
$this->denyAccessUnlessGranted(GymVoter::FIGHT, $gym);
```

### Dans Twig
```twig
{% if is_granted('FIGHT', gym) %}
  <button>Combattre</button>
{% endif %}
```

👉 Une seule règle, utilisée partout.

---

## 🧠 Pourquoi utiliser des Voters ?

### ❌ Sans Voter
```php
if ($user->getLevel() >= $gym->getRequiredLevel()) {
    ...
}
```

👉 logique dupliquée, difficile à maintenir

### ✅ Avec Voter
```php
$this->denyAccessUnlessGranted('FIGHT', $gym);
```

👉 centralisé, cohérent, testable

---

## 🧠 Règle mnémotechnique (à retenir)

> **Voter = QUI peut faire QUOI sur QUOI**

Si tu peux formuler :
> *“Est-ce que cet utilisateur peut faire X sur cet objet ?”*

Alors → Voter.

---

## 📋 Checklist rapide (avant de valider un Voter)
- [ ] la décision est-elle binaire (oui/non) ?
- [ ] porte-t-elle sur un utilisateur + un objet ?
- [ ] la règle est-elle métier et réutilisable ?
- [ ] aucune action effectuée ?

Si tu coches tout → ✅ bon Voter.

---

## 🧩 Bonnes pratiques d’architecture
- un Voter par ressource ou concept
- constantes pour les attributs (`VIEW`, `EDIT`, `FIGHT`)
- logique simple et lisible
- testable facilement (Unit tests)
- pas de DB lourde

---

## 📌 Résumé ultra court
- `Voter` = autorisation fine
- décide si une action est permise
- centralise les règles d’accès
- remplace les conditions dispersées
