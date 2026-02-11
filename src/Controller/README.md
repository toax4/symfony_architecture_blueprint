# 📁 `src/Controller/`

## 🎯 But du dossier
Les **Controllers** sont la **porte d’entrée HTTP** de l’application.  
Ils reçoivent une requête, délèguent le travail, et retournent une réponse.

🧠 **Image mentale**  
> Le Controller est le **Maître du Centre Pokémon** :  
> il accueille, oriente… mais **ne soigne pas lui-même**.

---

## ✅ Ce qu’on met ici
- la définition des **routes**
- la **réception des paramètres HTTP** (URL, query, body)
- l’**appel à un service métier**
- la construction de la **Response** :
  - HTML (Twig)
  - JSON
  - redirection
- des **vérifications simples** :
  - accès (`denyAccessUnlessGranted`)
  - existence d’une ressource (404)

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ calculs complexes
- ❌ accès direct à la base (requêtes Doctrine)
- ❌ `flush()` / transaction
- ❌ envoi de mail / génération PDF
- ❌ règles métier (“un dresseur ne peut attaquer que si…”)

👉 Si tu hésites : **ça n’a probablement rien à faire dans un Controller**.

---

## 🧩 Exemple Pokémon (bon Controller)

### 🎮 Cas d’usage  
> Un dresseur attaque une arène.

### Controller
```php
namespace App\Controller\Battle;

use App\Service\Battle\BattleService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class BattleController extends AbstractController
{
    #[Route('/battle/{gymId}/attack', name: 'battle_attack', methods: ['POST'])]
    public function attack(
        int $gymId,
        BattleService $battleService,
    ): Response {
        $this->denyAccessUnlessGranted('ROLE_TRAINER');

        $trainer = $this->getUser();

        $battleService->attackGym($trainer->getId(), $gymId);

        return $this->redirectToRoute('battle_result', [
            'gymId' => $gymId,
        ]);
    }
}
```

### Ce que fait ce Controller
- reçoit la requête
- récupère les paramètres
- délègue au **BattleService**
- retourne une réponse

👉 **Il ne sait PAS comment se déroule le combat.**

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function attack(int $gymId): Response
{
    $trainer = $this->getUser();

    // ❌ logique métier
    if ($trainer->getLevel() < 10) {
        throw new \Exception('Niveau insuffisant');
    }

    // ❌ accès DB
    $gym = $this->em->getRepository(Gym::class)->find($gymId);

    // ❌ logique métier + write
    $trainer->addBadge($gym->getBadge());
    $this->em->flush();

    // ❌ envoi de mail
    $this->mailer->send(...);

    return new Response('OK');
}
```

👉 Tout ça doit vivre ailleurs :
- **Service**
- **MessageHandler**
- **Validator**
- **EventSubscriber**

---

## 🧠 Règle mnémotechnique (à retenir)

> **Controller = ORCHESTRATEUR, PAS MUSICIEN**

Il dit :
- “toi, fais ça”
- “ensuite, fais ça”
- “voici la réponse”

Mais **il ne joue aucun instrument**.

---

## 📋 Checklist rapide (avant de valider un Controller)
- [ ] fait-il moins de ~30–40 lignes ?
- [ ] appelle-t-il un service métier ?
- [ ] retourne-t-il une Response claire ?
- [ ] aucune logique métier dedans ?
- [ ] aucun accès DB direct ?

Si tu coches tout → ✅ bon Controller.

---

## 🧩 Bonnes pratiques d’architecture
- 1 Controller = 1 **zone fonctionnelle** (Battle, Invoice, Trainer…)
- routes en **attributs**
- Controllers **final**
- pas de state dans le Controller
- dépendances injectées (autowire)

---

## 📌 Résumé ultra court
- Controller = **HTTP in / HTTP out**
- logique métier ailleurs
- fin, lisible, testable
