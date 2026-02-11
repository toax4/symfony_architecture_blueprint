# 🧪 Architecture des tests

Ce dossier regroupe **tous les tests automatisés** du projet.  
Ils servent à garantir que le code fonctionne, évolue sans régression  
et reste compréhensible dans le temps.

🧠 **Objectif**
- sécuriser les évolutions
- documenter le comportement attendu
- refactorer sans stress

🎮 **Fil rouge Pokémon** : on teste des combats, des factures, des parcours de dresseurs.

---

## 📂 Structure générale

```
tests/
├─ Unit/
├─ Integration/
└─ E2E/
```

Chaque type de test a **un rôle précis**.

---

## 🧪 `tests/Unit/` – Tests unitaires

### 🎯 Rôle
Tester **une classe isolée**, sans dépendances externes.

➡️ On vérifie :
- une règle métier
- un calcul
- un comportement précis

🧠 **Image mentale**
> Un test unitaire, c’est un **combat Pokémon en 1v1** :  
> aucun élément extérieur n’intervient.

### ✅ On teste ici
- Services métier
- Utils
- Validators
- méthodes d’Entity (invariants)

### ❌ On évite ici
- DB
- HTTP
- Twig
- Messenger

### 🧩 Exemple
```php
public function testTrainerCannotHaveMoreThanSixPokemons(): void
{
    $trainer = new Trainer();

    for ($i = 0; $i < 6; $i++) {
        $trainer->addPokemon(new Pokemon());
    }

    $this->expectException(LogicException::class);
    $trainer->addPokemon(new Pokemon());
}
```

---

## 🧪 `tests/Integration/` – Tests d’intégration

### 🎯 Rôle
Tester plusieurs briques **ensemble**, souvent avec la DB.

➡️ On vérifie :
- requêtes Repository
- transactions
- Services avec Doctrine

🧠 **Image mentale**
> Test d’intégration = **combat d’arène** :  
> plusieurs Pokémon, règles complètes, terrain réel.

### ✅ On teste ici
- Repositories
- Services avec DB
- ValueResolvers
- MessageHandlers (en sync)

### ❌ On évite ici
- navigateur réel
- parcours UI complets

### 🧩 Exemple
```php
public function testFindCampaignByStructureAndPublicId(): void
{
    $campaign = $this->campaignRepository
        ->findOneByStructureAndPublicId(1, 'CAMP-001');

    $this->assertNotNull($campaign);
}
```

---

## 🧪 `tests/E2E/` – Tests End-to-End (Panther)

### 🎯 Rôle
Tester **le point de vue utilisateur**, via un navigateur.

➡️ On vérifie :
- parcours complets
- rendu des pages
- formulaires
- sécurité basique

🧠 **Image mentale**
> Test E2E = **Ligue Pokémon** :  
> tout est réel, du début à la fin.

### ✅ On teste ici
- pages web
- formulaires
- navigation
- erreurs visibles

### ❌ On évite ici
- tester la logique métier fine
- multiplier les scénarios lourds

### 🧩 Exemple
```php
$client = static::createPantherClient();
$client->request('GET', '/battle/arena/1');

$this->assertSelectorTextContains('h1', 'Combat');
```

---

## 🧠 Règle mnémotechnique globale

> **Unit = RAPIDE & ISOLÉ**  
> **Integration = RÉEL & CIBLÉ**  
> **E2E = UTILISATEUR & LENT**

---

## 📋 Checklist globale des tests
- [ ] la logique métier est couverte en Unit ?
- [ ] les accès DB sont testés en Integration ?
- [ ] les parcours critiques sont testés en E2E ?
- [ ] pas de duplication inutile entre niveaux ?

---

## 🏁 Conclusion

Les tests ne sont pas là pour :
- “faire joli”
- atteindre un pourcentage

Ils sont là pour :
- **te protéger**
- **documenter**
- **oser refactorer**

👉 Un projet bien testé est un projet qui dure.
