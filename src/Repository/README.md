# 📁 `src/Repository/`

## 🎯 But du dossier
Les **Repositories** sont responsables de l’**accès aux données** (lecture/écriture) pour une Entity.  
Ils encapsulent les requêtes (QueryBuilder, DQL, SQL) pour éviter de disperser du code DB partout.

🧠 **Image mentale**  
> Le Repository, c’est le **Ranger du Parc Safari** :  
> il sait où trouver un Pokémon, comment le pister,  
> mais il ne décide pas de la stratégie de combat.

---

## ✅ Ce qu’on met ici
- des méthodes de recherche :
  - `findOneBy...`
  - `findBy...`
  - requêtes spécifiques (QueryBuilder)
- des méthodes de lecture optimisées :
  - listes paginées
  - filtres
  - statistiques simples
- des requêtes “contextuelles” :
  - `findOneByStructureAndPublicId(...)`
- éventuellement des méthodes utilitaires liées au stockage :
  - `save()` / `remove()` (optionnel, selon ton style)

👉 Un Repository = **requêtes + mapping DB → objets**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier (règles applicatives)
- ❌ orchestration (enchaîner des actions)
- ❌ génération de PDF / mail
- ❌ formatage d’affichage
- ❌ dépendances HTTP (Request, Session…)

👉 Le Repository parle **DB**, pas “métier” ni “web”.

---

## 🧩 Exemple Pokémon (bon Repository)

### 🎮 Cas d’usage  
> Retrouver une campagne via un identifiant “public” (`id_campagne_structure`)  
> + filtrer par la structure courante (multi-tenant).

### Repository
```php
namespace App\Repository;

use App\Entity\Campaign;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

final class CampaignRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, Campaign::class);
    }

    public function findOneByStructureAndPublicId(int $structureId, string $publicId): ?Campaign
    {
        return $this->createQueryBuilder('c')
            ->andWhere('c.idStructure = :structureId')
            ->andWhere('c.idCampagneStructure = :publicId')
            ->setParameter('structureId', $structureId)
            ->setParameter('publicId', $publicId)
            ->getQuery()
            ->getOneOrNullResult();
    }

    /**
     * @return Campaign[]
     */
    public function findActiveByStructure(int $structureId): array
    {
        return $this->createQueryBuilder('c')
            ->andWhere('c.idStructure = :structureId')
            ->andWhere('c.status = :status')
            ->setParameter('structureId', $structureId)
            ->setParameter('status', 'active')
            ->orderBy('c.createdAt', 'DESC')
            ->getQuery()
            ->getResult();
    }
}
```

### Ce que fait ce Repository
- centralise la requête multi-tenant
- évite de dupliquer le filtrage `structureId`
- retourne des Entities propres

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function closeExpiredCampaigns(): void
{
    // ❌ logique métier dans le repository
    // ❌ write + règles
    foreach ($this->findAll() as $campaign) {
        if ($campaign->isExpired()) {
            $campaign->close();
        }
    }
    $this->_em->flush();
}
```

👉 Tout ça doit vivre ailleurs :
- **Service / Manager** (use case)
- éventuellement un **MessageHandler** / **Command**

---

## 🧠 Règle mnémotechnique (à retenir)

> **Repository = “OÙ TROUVER ?”**  
> **Service = “QUE FAIRE ?”**

Le Repository :
- trouve
- filtre
- requête

Mais ne décide pas des règles métier.

---

## 📋 Checklist rapide (avant de valider un Repository)
- [ ] ne contient-il que de la logique d’accès DB ?
- [ ] les méthodes sont-elles nommées clairement ?
- [ ] les requêtes multi-tenant filtrent-elles bien par structure ?
- [ ] pas de règles métier ni d’orchestration ?
- [ ] pas de dépendances HTTP ?

Si tu coches tout → ✅ bon Repository.

---

## 🧩 Bonnes pratiques d’architecture
- un Repository par Entity (le plus souvent)
- méthodes orientées intention : `findActiveByStructure()`
- centraliser les filtres transverses (structure, tenant, soft-delete)
- éviter les méthodes “fourre-tout”
- si les requêtes de lecture deviennent trop spécifiques : créer un `Query`/`ReadModel` dédié

---

## 📌 Résumé ultra court
- Repository = **accès DB**
- requêtes centralisées
- pas de métier
- multi-tenant : filtrer par structure
