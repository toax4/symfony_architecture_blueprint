# 📁 `src/Exception/`

## 🎯 But du dossier
Ce dossier contient les **Exceptions métier personnalisées** de l’application.

Une Exception permet de signaler **une situation anormale ou interdite** dans le domaine,
sans mélanger cette logique avec :
- le HTTP
- l’affichage
- ou la technique

🧠 **Image mentale**  
> Une Exception, c’est l’**arbitre Pokémon** qui siffle :  
> *“Action interdite”*, *“Règle non respectée”*.

---

## ✅ Ce qu’on met ici
- des **exceptions métier explicites** :
  - `PokemonAlreadyFaintedException`
  - `TeamIsFullException`
  - `InsufficientPokeCoinsException`
- des classes **lisibles par le métier**
- des erreurs qui décrivent **le problème**, pas la solution

👉 Une Exception = **un signal**, pas un traitement.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique de rattrapage (retry, fallback)
- ❌ réponse HTTP (`JsonResponse`, status code)
- ❌ affichage utilisateur
- ❌ exceptions techniques (`PDOException`, etc.)

👉 L’Exception dit *quoi*, pas *comment gérer*.

---

## 🧩 Exemple Pokémon (bonne Exception)

### 🎮 Cas d’usage  
> Un dresseur essaie d’ajouter un 7ᵉ Pokémon à son équipe.

```php
namespace App\Exception;

final class TeamIsFullException extends \DomainException
{
    public function __construct()
    {
        parent::__construct('A team cannot contain more than 6 Pokémon.');
    }
}
```

### Utilisation
```php
if ($trainer->getPokemons()->count() >= 6) {
    throw new TeamIsFullException();
}
```

---

## 🔄 Où les Exceptions sont gérées ?

👉 **Pas ici.**

Les Exceptions sont **attrapées ailleurs**, selon le contexte :
- Controller (try/catch simple)
- EventSubscriber (ex: transformer en HTTP error)
- Middleware Kernel (global)

🧠 Exemple :
```php
try {
    $battleService->start($trainer, $gym);
} catch (InsufficientPokeCoinsException $e) {
    // message utilisateur / redirection
}
```

---

## 🧠 Pourquoi créer des Exceptions métier ?

### ❌ Sans Exceptions métier
```php
if (!$trainer->canFight()) {
    return false;
}
```

👉 ambigu, silencieux

### ✅ Avec Exceptions métier
```php
throw new TrainerNotAllowedToFightException();
```

👉 explicite, traçable, testable

---

## 🧠 Règle mnémotechnique (à retenir)

> **Exception = CAS INTERDIT**

Si tu peux dire :
> *“Cette situation ne devrait jamais arriver”*

Alors → Exception.

---

## 📋 Checklist rapide (avant de valider une Exception)
- [ ] décrit-elle une règle métier violée ?
- [ ] son nom est-il explicite ?
- [ ] hérite-t-elle d’une exception standard (`DomainException`) ?
- [ ] ne contient-elle aucune logique ?

Si tu coches tout → ✅ bonne Exception.

---

## 🧩 Bonnes pratiques d’architecture
- une Exception = une règle violée
- préférer plusieurs Exceptions précises
- éviter `RuntimeException` générique
- nommer avec intention métier
- documenter les cas d’exception importants

---

## 📌 Résumé ultra court
- `src/Exception/` = erreurs métier
- signalent une situation invalide
- pas de gestion, pas de HTTP
- rendent le code plus lisible
