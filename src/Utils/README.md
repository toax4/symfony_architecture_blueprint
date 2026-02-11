# 📁 `src/Utils/`

## 🎯 But du dossier
Le dossier **Utils** sert à regrouper des outils **réutilisables**, **purs**, et **sans contexte métier**.  
Ce sont des fonctions/classes “couteau suisse” qui rendent service partout, sans connaître le domaine (Pokémon, facture, etc.).

🧠 **Image mentale**  
> Utils, c’est la **Sacoche du dresseur** :  
> des objets utiles (corde sortie, repousse…),  
> mais aucun ne remplace une stratégie de combat (Service) ni un Pokémon (Entity).

---

## ✅ Ce qu’on met ici
- du code **pur** (pas d’effet de bord) :
  - formatage générique (dates, monnaie, tailles)
  - helpers string (`slug`, `normalize`, `mask`)
  - génération d’identifiants (`uuid`, tokens)
  - petits calculateurs génériques
- des classes **sans dépendances** (ou dépendances très légères)
- des fonctions faciles à tester

👉 Un Util = **réutilisable partout**, sans connaître l’application.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ logique métier (ex: calcul de remise “PokéMart”)
- ❌ orchestration (enchaîner plusieurs actions)
- ❌ accès DB
- ❌ dépendances HTTP (Request/Session/User)
- ❌ classes “fourre-tout” qui grossissent sans limite

👉 Si un “util” dépend d’un concept métier, ce n’est plus un util : c’est un **Service** du domaine concerné.

---

## 🧩 Exemple Pokémon (bon Util)

### 🎮 Cas d’usage  
> Masquer une adresse email dans l’interface : `s***@pokemon.trainer`.

### Util
```php
namespace App\Utils;

final class StringMasker
{
    public static function maskEmail(string $email): string
    {
        $email = trim($email);

        if (!str_contains($email, '@')) {
            return $email;
        }

        [$local, $domain] = explode('@', $email, 2);

        if ($local === '') {
            return '***@' . $domain;
        }

        $first = mb_substr($local, 0, 1);

        return $first . '***@' . $domain;
    }
}
```

### Ce que fait cet Util
- indépendant de Symfony/Doctrine
- déterministe (mêmes entrées → mêmes sorties)
- facilement testable
- réutilisable dans Twig, API, logs…

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```php
namespace App\Utils;

final class InvoiceUtils
{
    public function applyPokemonDiscount(Invoice $invoice): void
    {
        // ❌ dépend d’un concept métier (Invoice)
        // ❌ modifie des entités
        // ❌ risque de DB flush ailleurs
    }
}
```

👉 Ça doit vivre dans :
- `src/Service/Invoice/ApplyDiscountService.php` (ou équivalent par domaine)

---

## 🧠 Règle mnémotechnique (à retenir)

> **Utils = OUTILS GÉNÉRIQUES**  
> **Service = LOGIQUE MÉTIER**  
> **Repository = DB**

Si l’outil a besoin de connaître :
- “facture”, “campagne”, “combat”…
➡️ alors ce n’est pas un util.

---

## 📋 Checklist rapide (avant de valider un Util)
- [ ] est-il indépendant du métier ?
- [ ] aucun accès DB ?
- [ ] aucune dépendance HTTP ?
- [ ] déterministe et testable ?
- [ ] n’a-t-il pas vocation à devenir un Service ?

Si tu coches tout → ✅ bon Util.

---

## 🧩 Bonnes pratiques d’architecture
- préférer des noms précis : `StringMasker`, `Slugger`, `MoneyFormatter`
- éviter `Helper.php` ou `Utils.php` génériques
- éviter les méthodes énormes
- privilégier le code pur
- si ça grossit : créer des sous-dossiers (`Utils/String`, `Utils/Date`, `Utils/Format`)

---

## 📌 Résumé ultra court
- Utils = **boîte à outils**
- code générique, pur, réutilisable
- pas de métier, pas de DB, pas d’HTTP
- attention au “fourre-tout”
