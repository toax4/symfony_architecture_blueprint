# 📁 `src/EventSubscriber/`

## 🎯 But du dossier
Les **EventSubscribers** permettent d’**intercepter le cycle de vie de l’application Symfony**  
et d’exécuter du code **transversal**, indépendamment des Controllers.

Ils sont l’équivalent des **middlewares** dans d’autres frameworks.

🧠 **Image mentale**  
> Un EventSubscriber, c’est un **Agent de la Ligue Pokémon** :  
> il observe ce qui se passe partout,  
> et intervient **sans participer directement au combat**.

---

## ✅ Ce qu’on met ici
- des comportements **transversaux** :
  - logging des routes
  - audit utilisateur
  - gestion de la locale
  - headers HTTP globaux
  - sécurité transversale
- des actions déclenchées par des **événements Symfony** :
  - `kernel.request`
  - `kernel.controller`
  - `kernel.response`
  - `kernel.exception`

👉 Ils s’appliquent **avant / après** les Controllers.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ règles applicatives complexes
- ❌ traitements longs ou bloquants
- ❌ génération de réponse métier
- ❌ accès DB massif ou non maîtrisé

👉 Un Subscriber doit rester **léger et rapide**.

---

## 🧩 Exemple Pokémon (bon EventSubscriber)

### 🎮 Cas d’usage  
> Logger chaque appel à une route de combat.

### EventSubscriber
```php
namespace App\EventSubscriber;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\KernelEvents;

final class BattleRouteLoggerSubscriber implements EventSubscriberInterface
{
    public function __construct(
        private BattleLogService $battleLogService,
    ) {}

    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::REQUEST => 'onKernelRequest',
        ];
    }

    public function onKernelRequest(RequestEvent $event): void
    {
        $request = $event->getRequest();

        if (!$request->attributes->get('_route')) {
            return;
        }

        if (!str_starts_with($request->attributes->get('_route'), 'battle_')) {
            return;
        }

        $this->battleLogService->log(
            route: $request->attributes->get('_route'),
            user: $request->getUser(),
            datetime: new \DateTimeImmutable(),
        );
    }
}
```

### Ce que fait ce Subscriber
- intercepte la requête
- filtre les routes concernées
- délègue le vrai travail à un **Service**
- n’altère pas la logique métier

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function onKernelRequest(RequestEvent $event): void
{
    // ❌ logique métier
    $this->battleService->resolveBattle();

    // ❌ accès DB lourd
    $this->entityManager->flush();

    // ❌ traitement long
    sleep(5);
}
```

👉 Tout ça doit vivre ailleurs :
- **Service**
- **MessageHandler** (async)
- **Command**

---

## 🧠 Règle mnémotechnique (à retenir)

> **EventSubscriber = OBSERVATEUR GLOBAL**

Il :
- observe
- filtre
- déclenche

Mais **ne décide pas du métier**.

---

## 📋 Checklist rapide (avant de valider un Subscriber)
- [ ] agit-il sur un événement clair et documenté ?
- [ ] est-il rapide (pas de traitement long) ?
- [ ] délègue-t-il à un Service si besoin ?
- [ ] pas de logique métier dedans ?
- [ ] impact transversal assumé et compris ?

Si tu coches tout → ✅ bon EventSubscriber.

---

## 🧩 Bonnes pratiques d’architecture
- un Subscriber = **une responsabilité**
- noms explicites : `LocaleSubscriber`, `AuditSubscriber`, `BattleRouteLoggerSubscriber`
- filtrer tôt (routes, méthodes, conditions)
- éviter les effets de bord
- préférer l’async si traitement lourd

---

## 📌 Résumé ultra court
- EventSubscriber = **middleware Symfony**
- logique transverse uniquement
- léger, rapide, global
- jamais de métier lourd dedans
