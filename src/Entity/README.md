# 📁 `src/Entity/`

## 🎯 But du dossier
Les **Entities** représentent les objets **persistés en base de données** (via Doctrine).  
Elles portent l’**état** (données) et peuvent contenir des **invariants** simples pour garantir une cohérence minimale.

🧠 **Image mentale**  
> Une Entity, c’est un **Pokémon dans ton Pokédex** :  
> il a des stats (état) et des règles de base (invariants),  
> mais ce n’est pas lui qui décide de la stratégie de combat (métier complexe).

---

## ✅ Ce qu’on met ici
- les **propriétés persistées** (colonnes DB)
- les **relations Doctrine** (`ManyToOne`, `OneToMany`, etc.)
- des **méthodes métier simples** qui protègent l’état :
  - `addItem()` / `removeItem()`
  - `markAsPaid()`
  - `levelUp()`
  - `addBadge()`
- des **invariants** simples :
  - refuser une quantité négative
  - empêcher une date incohérente
- éventuellement des **Value Objects embeddables** (si tu en utilises)

---

## ❌ Ce qu’on ne met PAS ici
- ❌ accès DB (repositories / requêtes)
- ❌ appels à des services (mailer, pdf, API…)
- ❌ logique métier complexe / orchestrations (ça va dans un Service/Manager)
- ❌ logique HTTP / Twig
- ❌ “formatage d’affichage” (prix formaté, dates en string…)

👉 Une Entity doit rester **cohérente**, pas “tout savoir faire”.

---

## 🧩 Exemple Pokémon (bonne Entity)

### 🎮 Cas d’usage  
> Une facture PokéMart avec des lignes (items) et un total.

### Entity (extrait simplifié)
```php
namespace App\Entity;

use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Invoice
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 30)]
    private string $number;

    #[ORM\Column(length: 20)]
    private string $status = 'pending'; // pending | paid | cancelled

    #[ORM\OneToMany(mappedBy: 'invoice', targetEntity: InvoiceLine::class, cascade: ['persist'], orphanRemoval: true)]
    private Collection $lines;

    public function __construct(string $number)
    {
        $this->number = $number;
        $this->lines = new ArrayCollection();
    }

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getNumber(): string
    {
        return $this->number;
    }

    public function getStatus(): string
    {
        return $this->status;
    }

    public function markAsPaid(): void
    {
        if ($this->status === 'cancelled') {
            throw new \LogicException('Impossible de payer une facture annulée.');
        }

        $this->status = 'paid';
    }

    public function addLine(InvoiceLine $line): void
    {
        if ($line->getQuantity() <= 0) {
            throw new \InvalidArgumentException('La quantité doit être positive.');
        }

        if (!$this->lines->contains($line)) {
            $this->lines->add($line);
            $line->setInvoice($this);
        }
    }

    public function getLines(): Collection
    {
        return $this->lines;
    }
}
```

### Ce que cette Entity fait bien
- elle protège son état (invariants simples)
- elle gère ses relations (`addLine` garde la cohérence)
- elle expose des méthodes métier lisibles (`markAsPaid`)

👉 Elle ne calcule pas un PDF, n’envoie pas de mail, ne fait pas de SQL.

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
class Invoice
{
    public function sendEmailAndGeneratePdf(): void
    {
        // ❌ dépendance à des services externes
        $this->mailer->send(...);
        $this->pdfGenerator->generate(...);

        // ❌ write DB ici
        $this->entityManager->flush();
    }

    public function getTotalFormatted(): string
    {
        // ❌ formatage affichage dans l’Entity
        return number_format($this->total, 2, ',', ' ') . ' ₽';
    }
}
```

👉 Tout ça doit vivre ailleurs :
- **Service** (orchestration)
- **MessageHandler** (async)
- **Twig Filter** / **ViewModel** (formatage)

---

## 🧠 Règle mnémotechnique (à retenir)

> **Entity = ÉTAT + INVARIANTS**
>
> - “Je suis cohérente” ✅  
> - “Je fais tourner l’appli” ❌

---

## 📋 Checklist rapide (avant de valider une Entity)
- [ ] pas d’accès DB direct (aucun repository/EntityManager) ?
- [ ] pas d’appels à des services externes ?
- [ ] les méthodes protègent-elles la cohérence (invariants) ?
- [ ] relations gérées proprement (`add/remove` synchronisent des deux côtés) ?
- [ ] pas de formatage d’affichage ?

Si tu coches tout → ✅ bonne Entity.

---

## 🧩 Bonnes pratiques d’architecture
- privilégier des **constructeurs cohérents** (plutôt que 20 setters)
- limiter les setters publics (pas obligatoire, mais souvent plus propre)
- exposer des méthodes métier explicites : `markAsPaid()`, `addBadge()`, `addLine()`
- garder l’Entity **testable** (sans dépendances)
- si le métier devient complexe → déplacer vers un **Service**

---

## 📌 Résumé ultra court
- Entity = **objet persisté**
- garde un état cohérent
- invariants simples OK
- pas de DB/service/formatage dedans
