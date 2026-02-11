# 📁 `src/Message/`

## 🎯 But du dossier
Les **Messages** représentent des **intentions à exécuter**, souvent de manière **asynchrone** via Symfony Messenger.  
Ils décrivent **quoi faire**, pas **comment le faire**.

🧠 **Image mentale**  
> Un Message, c’est une **Pokéball lancée** :  
> elle contient juste les infos nécessaires,  
> et quelqu’un d’autre se charge du combat.

---

## ✅ Ce qu’on met ici
- des **DTO immuables** décrivant une action :
  - envoyer un mail
  - générer un PDF
  - recalculer des stats
- uniquement des **données simples** :
  - `int`, `string`, `array`, `DateTimeInterface`
- des messages **transportables** (sync ou async)

👉 Un Message = **une intention + des données**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier
- ❌ appels à des services
- ❌ accès DB
- ❌ dépendances injectées
- ❌ code conditionnel complexe

👉 Un Message ne “fait rien”, il **demande**.

---

## 🧩 Exemple Pokémon (bon Message)

### 🎮 Cas d’usage  
> Après avoir vaincu une arène, envoyer un certificat au dresseur.

### Message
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

### Ce que fait ce Message
- transporte uniquement les données nécessaires
- ne dépend de rien
- peut être sérialisé et mis en queue
- est réutilisable (sync ou async)

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
final class SendGymCertificateMessage
{
    public function __construct(
        private MailerInterface $mailer, // ❌ service injecté
        private EntityManagerInterface $em, // ❌ DB
    ) {}
}
```

👉 Tout ça doit vivre ailleurs :
- **MessageHandler**
- **Service**

---

## 🧠 Règle mnémotechnique (à retenir)

> **Message = DEMANDE, PAS ACTION**

Il dit :
- “fais ça”
- “avec ces données”

Mais **il ne sait pas comment**.

---

## 📋 Checklist rapide (avant de valider un Message)
- [ ] contient-il uniquement des données ?
- [ ] aucune dépendance injectée ?
- [ ] est-il sérialisable ?
- [ ] son nom exprime-t-il clairement une intention ?
- [ ] immuable (`readonly`) ?

Si tu coches tout → ✅ bon Message.

---

## 🧩 Bonnes pratiques d’architecture
- un Message = **une intention**
- nom explicite : `SendGymCertificateMessage`
- préférer des propriétés publiques `readonly`
- aucune logique dedans
- utilisable en sync **et** async

---

## 📌 Résumé ultra court
- Message = **DTO d’intention**
- données uniquement
- pas de logique
- prêt pour la queue
