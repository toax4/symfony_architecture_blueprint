# 📁 `src/Service/`

## 🎯 But du dossier
Les **Services** contiennent la **logique applicative / métier** : ce sont eux qui savent “quoi faire”  
pour répondre à un besoin (use-case), en orchestrant Entities, Repositories, transactions, events, messages…

🧠 **Image mentale**  
> Un Service, c’est le **Stratège du combat Pokémon** :  
> il connaît les règles, les enchaînements, les effets,  
> et décide comment gagner… sans gérer l’interface (Controller) ni la DB brute (Repository).

---

## ✅ Ce qu’on met ici
- des **use-cases** / intentions métiers :
  - `WinGymBattleService`
  - `CreateInvoiceService`
  - `CloseExpiredCampaignsService`
- orchestration entre :
  - Entities
  - Repositories
  - transactions (`wrapInTransaction`)
  - Messenger (dispatch messages)
  - EventDispatcher (si besoin)
- règles métier (validations de cohérence applicative)
- calculs métier (totaux facture, statuts, transitions)

👉 Un Service = **“que faire et dans quel ordre”**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique HTTP (Request/Response, sessions directes…)
- ❌ rendu Twig (sauf génération HTML pour PDF/email via renderer dédié)
- ❌ requêtes DB partout (ça va dans Repository)
- ❌ “god service” qui fait tout (ex: `PokemonService` énorme)

👉 Un Service doit rester **centré sur une intention**.

---

## 🧩 Exemple Pokémon (bon Service)

### 🎮 Cas d’usage  
> Vaincre une arène : enregistrer victoire + donner badge + créer certificat + envoyer mail (async).

### Service
```php
namespace App\Service\Battle;

use App\Entity\GymVictory;
use App\Message\SendGymCertificateMessage;
use App\Repository\GymRepository;
use App\Repository\TrainerRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\Messenger\MessageBusInterface;

final class WinGymBattleService
{
    public function __construct(
        private EntityManagerInterface $em,
        private TrainerRepository $trainerRepository,
        private GymRepository $gymRepository,
        private MessageBusInterface $bus,
    ) {}

    public function win(int $trainerId, int $gymId): void
    {
        $this->em->wrapInTransaction(function () use ($trainerId, $gymId): void {
            $trainer = $this->trainerRepository->find($trainerId);
            $gym = $this->gymRepository->find($gymId);

            if (!$trainer || !$gym) {
                throw new \InvalidArgumentException('Trainer ou Gym introuvable.');
            }

            // règles métier simples
            if ($trainer->hasBadge($gym->getBadge())) {
                return; // déjà gagné
            }

            // 1) état
            $trainer->addBadge($gym->getBadge());
            $trainer->addPokeCoins(500);

            // 2) persistance
            $victory = new GymVictory($trainer, $gym, new \DateTimeImmutable());
            $this->em->persist($victory);
        });

        // 3) async (hors transaction)
        $this->bus->dispatch(new SendGymCertificateMessage(
            trainerId: $trainerId,
            gymId: $gymId,
            wonAt: new \DateTimeImmutable(),
        ));
    }
}
```

### Ce que fait ce Service
- gère la transaction DB proprement
- applique les règles métier
- délègue l’async à Messenger
- reste indépendant du HTTP

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
final class PokemonService
{
    public function doEverything(): void
    {
        // ❌ trop de responsabilités
        // ❌ mélange battle + facture + mails + pdf + admin...
    }
}
```

👉 À la place :
- 1 service = 1 intention
- découper par domaine (Battle, Invoice, Trainer)

---

## 🧠 Règle mnémotechnique (à retenir)

> **Service = “QUE FAIRE ?”**  
> **Repository = “OÙ TROUVER ?”**  
> **Controller = “HTTP IN/OUT”**

---

## 📋 Checklist rapide (avant de valider un Service)
- [ ] le Service a-t-il une intention claire (nom explicite) ?
- [ ] contient-il la logique métier (pas le Controller) ?
- [ ] utilise-t-il les Repositories pour la DB ?
- [ ] gère-t-il transaction/async proprement ?
- [ ] n’est-il pas devenu un “god service” ?

Si tu coches tout → ✅ bon Service.

---

## 🧩 Bonnes pratiques d’architecture
- nommage explicite orienté action : `CreateInvoiceService`, `WinGymBattleService`
- Services **final**
- injection par constructeur (autowire)
- éviter les méthodes statiques
- si ça grossit : découper en sous-services ou en use-cases
- si c’est cross-projet : déplacer dans `Shared/`

---

## 📌 Résumé ultra court
- Service = **cœur métier**
- orchestre Entities + Repositories
- gère transactions et async
- pas d’HTTP, pas de “god class”
