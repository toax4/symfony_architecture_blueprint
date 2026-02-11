# 📁 `src/Command/`

## 🎯 But du dossier
Les **Commands** permettent d’exécuter des **actions applicatives via la ligne de commande** (`bin/console`).  
Elles servent à lancer des tâches manuelles, planifiées ou techniques **hors HTTP**.

🧠 **Image mentale**  
> Une Command, c’est un **ordre donné à un Champion Pokémon** :  
> il exécute une mission précise, de bout en bout, **sans interface graphique**.

---

## ✅ Ce qu’on met ici
- des tâches **techniques** :
  - nettoyage de données
  - recalculs
  - imports / exports
- des tâches **métier batch** :
  - clôturer des factures
  - envoyer des rappels
  - générer des rapports
- des commandes d’**aide / debug**
- des commandes planifiables (cron)

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique HTTP
- ❌ rendu Twig / Response
- ❌ logique métier complexe *directement*
- ❌ accès DB non maîtrisé
- ❌ code dupliqué déjà présent dans un Service

👉 Une Command **orchesTRE**, elle ne fait pas tout elle-même.

---

## 🧩 Exemple Pokémon (bonne Command)

### 🎮 Cas d’usage  
> Recalculer les points de ligue de tous les dresseurs.

### Command
```php
namespace App\Command;

use App\Service\Trainer\LeaguePointsService;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

#[AsCommand(
    name: 'pokemon:league:recalculate',
    description: 'Recalcule les points de ligue de tous les dresseurs',
)]
final class RecalculateLeaguePointsCommand extends Command
{
    public function __construct(
        private LeaguePointsService $leaguePointsService,
    ) {
        parent::__construct();
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $this->leaguePointsService->recalculateAll();

        $output->writeln('<info>Recalcul terminé avec succès.</info>');

        return Command::SUCCESS;
    }
}
```

### Ce que fait cette Command
- est appelée depuis le CLI
- délègue le vrai travail à un **Service**
- affiche un feedback utilisateur
- retourne un code de sortie clair

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
protected function execute(InputInterface $input, OutputInterface $output): int
{
    // ❌ logique métier
    foreach ($this->em->getRepository(Trainer::class)->findAll() as $trainer) {
        $trainer->setPoints($trainer->getLevel() * 42);
        $this->em->persist($trainer);
    }

    // ❌ transaction cachée
    $this->em->flush();

    // ❌ aucun service réutilisable
    return Command::SUCCESS;
}
```

👉 Ce code doit vivre dans :
- **Service**
- éventuellement appelé par la Command

---

## 🧠 Règle mnémotechnique (à retenir)

> **Command = CHEF D’ORCHESTRE CLI**

Elle :
- déclenche
- ordonne
- affiche

Mais **ne fait pas le travail métier elle-même**.

---

## 📋 Checklist rapide (avant de valider une Command)
- [ ] la Command fait-elle moins de ~50 lignes ?
- [ ] appelle-t-elle un ou plusieurs Services ?
- [ ] le nom est-il clair et explicite (`pokemon:action:detail`) ?
- [ ] retourne-t-elle `Command::SUCCESS` ou `FAILURE` ?
- [ ] aucun code métier lourd dedans ?

Si tout est bon → ✅ bonne Command.

---

## 🧩 Bonnes pratiques d’architecture
- nommage clair : `domaine:action:detail`
- utiliser `#[AsCommand]`
- Commands **final**
- dépendances injectées (autowire)
- une Command = une intention

---

## 📌 Résumé ultra court
- Command = **entrée CLI**
- orchestration uniquement
- logique métier dans les Services
- testable et planifiable
