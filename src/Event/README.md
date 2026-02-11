# 📁 `src/Event/`

## 🎯 But du dossier
Ce dossier contient les **Events métier** de l’application.

Un Event représente **un fait qui s’est produit dans le domaine**, sans décrire ce qu’il faut faire ensuite.
Il sert à **annoncer** quelque chose, pas à agir.

🧠 **Image mentale**  
> Un Event, c’est une **annonce officielle de la Ligue Pokémon** :  
> *“Un Pokémon vient d’être soigné”*,  
> *“Une facture vient d’être payée”*.

---

## ✅ Ce qu’on met ici
- des **events métier**, au passé :
  - `PokemonHealedEvent`
  - `InvoicePaidEvent`
  - `TrainerLeveledUpEvent`
- uniquement :
  - des données
  - des getters
- des objets **immuables** (autant que possible)

👉 Un Event = **“il s’est passé quelque chose”**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ appels à des services
- ❌ accès DB
- ❌ réactions (ça va dans `EventSubscriber/`)
- ❌ code conditionnel complexe

👉 Un Event **n’agit pas**, il informe.

---

## 🧩 Exemple Pokémon (bon Event)

### 🎮 Cas d’usage  
> Un Pokémon vient d’être soigné.

### Event
```php
namespace App\Event;

use App\Entity\Pokemon;

final class PokemonHealedEvent
{
    public function __construct(
        private readonly Pokemon $pokemon,
    ) {}

    public function getPokemon(): Pokemon
    {
        return $this->pokemon;
    }
}
```

### Ce que fait cet Event
- transporte l’information
- ne connaît pas les conséquences
- peut être écouté par 1 ou N Subscribers

---

## 🔄 Comment un Event est utilisé

Flux classique :
```
Service
  ↓
Event (dispatch)
  ↓
EventSubscriber (réaction)
```

👉 Le Service **émet**, le Subscriber **réagit**.

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
final class PokemonHealedEvent
{
    public function orderPotions(): void
    {
        // ❌ un Event ne déclenche rien
    }
}
```

👉 Les réactions vont dans :
- `EventSubscriber/`
- ou via `Message` + `MessageHandler`

---

## 🧠 Règle mnémotechnique (à retenir)

> **Event = NOM AU PASSÉ**

Si tu peux dire :
> *“Il s’est passé X”*

Alors c’est probablement un Event.

---

## 📋 Checklist rapide (avant de valider un Event)
- [ ] le nom décrit-il un fait passé ?
- [ ] contient-il uniquement des données ?
- [ ] aucune logique métier ?
- [ ] aucune dépendance externe ?
- [ ] immuable ou quasi-immuable ?

Si tu coches tout → ✅ bon Event.

---

## 🧩 Bonnes pratiques d’architecture
- un Event = un fait métier
- noms explicites et au passé
- éviter les Events “fourre-tout”
- ne pas multiplier les Events inutilement
- préférer peu d’Events, mais bien nommés

---

## 📌 Résumé ultra court
- `src/Event/` = faits métier
- objets simples, immuables
- pas de logique
- servent à découpler le code
