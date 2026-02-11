# 📁 `src/Http/ValueResolver/`

## 🎯 But du dossier
Les **ValueResolvers** (Argument Value Resolvers) permettent de **transformer des paramètres HTTP**  
(en particulier ceux de la route) en **objets utilisables directement dans un Controller**.

Ils évitent de répéter partout :
- récupérer un paramètre
- vérifier un contexte (ex: structure en session)
- faire un `find*()`
- gérer les 404 / accès

🧠 **Image mentale**  
> Un ValueResolver, c’est un **Pokédex intelligent** :  
> tu lui donnes un identifiant (“Pikachu #25”),  
> et il te retourne directement le bon Pokémon **déjà trouvé**.

---

## ✅ Ce qu’on met ici
- des classes qui **résolvent** un argument de Controller :
  - un paramètre de route → une Entity/DTO
  - un couple (id + contexte) → l’objet final
- des vérifications simples :
  - 404 si pas trouvé
  - filtrage par contexte (structure, user…)
- du “glue code” HTTP → objet

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier complexe
- ❌ traitements longs
- ❌ write DB (persist/flush)
- ❌ orchestration de use-cases

👉 Un Resolver **prépare l’objet**, il ne fait pas “l’action”.

---

## 🧩 Exemple Pokémon (bon ValueResolver)

### 🎮 Cas d’usage  
> Route : `/campagne/{id_campagne_structure}`  
> On veut résoudre **Campaign** en filtrant avec `id_structure` (session / user).

### Controller (propre)
```php
#[Route('/campagne/{id_campagne_structure}', name: 'campagne_show')]
public function show(Campaign $campaign): Response
{
    // Ici, pas de find(), pas de logique de résolution : c’est déjà fait ✅
    return $this->render('pages/campagne/show.html.twig', [
        'campaign' => $campaign,
    ]);
}
```

### ValueResolver
```php
namespace App\Http\ValueResolver;

use App\Entity\Campaign;
use App\Repository\CampaignRepository;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpKernel\Controller\ValueResolverInterface;
use Symfony\Component\HttpKernel\ControllerMetadata\ArgumentMetadata;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

final class CampaignValueResolver implements ValueResolverInterface
{
    public function __construct(
        private CampaignRepository $campaignRepository,
        private StructureContext $structureContext,
    ) {}

    public function resolve(Request $request, ArgumentMetadata $argument): iterable
    {
        if ($argument->getType() !== Campaign::class) {
            return [];
        }

        $idCampagneStructure = $request->attributes->get('id_campagne_structure');
        if (!$idCampagneStructure) {
            return [];
        }

        $structureId = $this->structureContext->getStructureId(); // session/user/etc.

        $campaign = $this->campaignRepository->findOneByStructureAndPublicId(
            structureId: $structureId,
            publicId: (string) $idCampagneStructure,
        );

        if (!$campaign) {
            throw new NotFoundHttpException('Campagne introuvable.');
        }

        return [$campaign];
    }
}
```

### Ce que fait ce Resolver
- détecte le type attendu (`Campaign`)
- lit le paramètre de route
- applique le contexte structure
- charge la bonne campagne
- renvoie l’objet directement au Controller

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function resolve(Request $request, ArgumentMetadata $argument): iterable
{
    // ❌ logique métier
    $this->campaignService->closeOldCampaigns();

    // ❌ write DB
    $this->entityManager->flush();

    return [];
}
```

👉 Tout ça doit vivre ailleurs :
- **Service**
- **Command**
- **MessageHandler**

---

## 🧠 Règle mnémotechnique (à retenir)

> **ValueResolver = TRADUCTEUR HTTP → OBJET**

Il :
- traduit un paramètre
- applique un contexte
- retourne un objet prêt

Mais **ne fait pas le métier**.

---

## 📋 Checklist rapide (avant de valider un ValueResolver)
- [ ] résout-il un type précis (Entity/DTO) ?
- [ ] filtre-t-il tôt (type, param, contexte) ?
- [ ] gère-t-il le “not found” (404) proprement ?
- [ ] aucun persist/flush ?
- [ ] aucune logique métier complexe ?

Si tu coches tout → ✅ bon ValueResolver.

---

## 🧩 Bonnes pratiques d’architecture
- un Resolver = **un type d’argument**
- noms explicites : `CampaignValueResolver`, `InvoiceValueResolver`
- utiliser des méthodes repository dédiées (`findOneByStructureAndPublicId`)
- centraliser le contexte dans un service (`StructureContext`)
- rester “read-only”

---

## 📌 Résumé ultra court
- ValueResolver = conversion **route → objet**
- évite les `find()` dans les Controllers
- applique le contexte (structure/user)
- simple, rapide, read-only
