# 📁 `src/MessageHandler/`

## 🎯 But du dossier
Les **MessageHandlers** exécutent le travail décrit par un **Message**.  
Ils contiennent le “comment faire” (traitement) et sont souvent utilisés pour les tâches **asynchrones** (queues).

🧠 **Image mentale**  
> Le Message, c’était la **Pokéball lancée**.  
> Le MessageHandler, c’est le **combat qui se déroule** :  
> il ouvre la Pokéball et exécute l’action.

---

## ✅ Ce qu’on met ici
- des handlers qui traitent un message précis :
  - envoi d’e-mail
  - génération PDF
  - export
  - synchronisation externe
- appels à des **Services**
- accès DB maîtrisé (via repositories/services)
- gestion des cas d’erreurs (exceptions, not found, idempotence)

👉 Un Handler = **un Message → une action**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique HTTP (Request/Response)
- ❌ rendu Twig pour une page utilisateur (sauf template email/pdf en interne)
- ❌ gros “god handler” qui fait tout
- ❌ duplication de logique métier déjà dans un Service

👉 Un Handler doit rester **lisible** et **spécifique**.

---

## 🧩 Exemple Pokémon (bon MessageHandler)

### 🎮 Cas d’usage  
> Envoyer le certificat de victoire d’arène (générer PDF + mail).

### Message (rappel)
```php
namespace App\Message;

final class SendGymCertificateMessage
{
    public function __construct(
        public readonly int $trainerId,
        public readonly int $gymId,
        public readonly \DateTimeImmutable $wonAt,
    ) {}
}
```

### MessageHandler
```php
namespace App\MessageHandler;

use App\Entity\Trainer;
use App\Entity\Gym;
use App\Message\SendGymCertificateMessage;
use App\Service\Pdf\CertificatePdfGenerator;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\Mailer\MailerInterface;
use Symfony\Component\Mime\Email;
use Symfony\Component\Messenger\Attribute\AsMessageHandler;

#[AsMessageHandler]
final class SendGymCertificateMessageHandler
{
    public function __construct(
        private EntityManagerInterface $em,
        private CertificatePdfGenerator $pdfGenerator,
        private MailerInterface $mailer,
    ) {}

    public function __invoke(SendGymCertificateMessage $message): void
    {
        $trainer = $this->em->find(Trainer::class, $message->trainerId);
        $gym = $this->em->find(Gym::class, $message->gymId);

        if (!$trainer || !$gym) {
            // Le message n'est plus applicable : on sort proprement.
            return;
        }

        $pdfBytes = $this->pdfGenerator->generate(trainer: $trainer, gym: $gym, wonAt: $message->wonAt);

        $email = (new Email())
            ->from('no-reply@pokemart.test')
            ->to($trainer->getEmail())
            ->subject('🏆 Certificat de victoire d’arène')
            ->text('Bravo ! Ton certificat est en pièce jointe.')
            ->attach($pdfBytes, 'certificat.pdf', 'application/pdf');

        $this->mailer->send($email);
    }
}
```

### Ce que fait ce Handler
- reçoit un Message
- récupère les entités nécessaires
- génère un PDF
- envoie un e-mail
- reste autonome et testable

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
public function __invoke(SendGymCertificateMessage $message): void
{
    // ❌ trop de logique métier ici
    // ❌ mélange orchestration + calculs + règles
    // ❌ difficile à tester et à maintenir
    $this->battleService->resolveFullBattleAndRewardsAndEmails(...);
}
```

👉 Si ça devient gros :
- extraire dans un **Service** (use-case)
- garder le Handler comme **orchestrateur**
- ou découper en plusieurs messages

---

## 🧠 Règle mnémotechnique (à retenir)

> **MessageHandler = EXÉCUTEUR**

Il :
- exécute
- délègue
- gère l’erreur

Mais **reste spécifique et clair**.

---

## 📋 Checklist rapide (avant de valider un MessageHandler)
- [ ] traite-t-il un seul Message ?
- [ ] délègue-t-il au bon Service si la logique grossit ?
- [ ] gère-t-il le cas “data introuvable” proprement ?
- [ ] pas de logique HTTP ?
- [ ] est-il idempotent si possible (ré-exécution safe) ?

Si tu coches tout → ✅ bon MessageHandler.

---

## 🧩 Bonnes pratiques d’architecture
- un Handler = **un Message**
- noms explicites : `SendGymCertificateMessageHandler`
- utiliser `#[AsMessageHandler]`
- privilégier l’async pour les tâches lentes
- penser “retry” : un handler peut être rejoué

---

## 📌 Résumé ultra court
- MessageHandler = exécute un **Message**
- contient le “comment”
- souvent async (queue)
- spécifique, lisible, testable
