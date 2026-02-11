# 📁 `templates/emails/`

## 🎯 But du dossier
Ce dossier contient **tous les templates Twig utilisés pour les emails** envoyés par l’application  
(certificats, notifications, confirmations, alertes…).

Ces templates sont pensés pour :
- être lisibles dans les clients mail
- être indépendants des pages web
- être réutilisables et testables

🧠 **Image mentale**  
> `templates/emails/`, c’est le **Corbeau messager de la Ligue Pokémon** :  
> il transporte des messages importants,  
> clairs, fiables, et lisibles partout (même sur de vieux Pokédex 😄).

---

## ✅ Ce qu’on met ici
- des templates Twig **dédiés aux emails**
- du HTML simple et robuste (mail-safe)
- des versions texte si besoin
- des emails métier :
  - certificat de victoire
  - facture payée
  - rappel / notification

👉 Un template email = **un message envoyé à un humain**.

---

## ❌ Ce qu’on ne met PAS ici
- ❌ layouts de pages web
- ❌ composants UI complexes (JS, animations)
- ❌ CSS moderne non supporté par les clients mail
- ❌ logique métier

👉 Un email doit rester **simple et fiable**.

---

## 🧩 Exemple Pokémon (bon email)

### 🎮 Cas d’usage  
> Envoyer le certificat de victoire d’une arène.

### Template
> `templates/emails/gym_certificate.html.twig`
```twig
<!DOCTYPE html>
<html>
  <body>
    <h1>🏆 Félicitations {{ trainer.firstName }} !</h1>

    <p>
      Tu as vaincu l’arène <strong>{{ gym.name }}</strong>
      le {{ wonAt|date('d/m/Y') }}.
    </p>

    <p>
      Ton certificat officiel est en pièce jointe.
    </p>

    <p>
      Bonne chance pour la suite de ton aventure Pokémon !
    </p>
  </body>
</html>
```

---

## 🚨 Exemple à NE PAS faire (anti-pattern)

```twig
{# ❌ CSS complexe / dépendance web #}
<div class="grid grid-cols-3 animate-fade-in">
  <script>alert('hello')</script>
</div>
```

👉 Beaucoup de clients mail :
- bloquent le JS
- ignorent le CSS moderne
- cassent les layouts complexes

---

## 🧠 Règle mnémotechnique (à retenir)

> **Email = ROBUSTE > JOLI**

Un email :
- doit s’afficher partout
- doit rester lisible
- peut être simple visuellement

---

## 📋 Checklist rapide (avant de valider un template email)
- [ ] HTML simple (tables / blocs) ?
- [ ] pas de JS ?
- [ ] CSS minimal et inline si nécessaire ?
- [ ] message clair et compréhensible ?
- [ ] données passées depuis le Service / Handler ?

Si tu coches tout → ✅ bon template email.

---

## 🧩 Bonnes pratiques d’architecture
- 1 fichier = 1 email
- noms explicites : `invoice_paid.html.twig`, `gym_certificate.html.twig`
- éviter les layouts trop abstraits
- tester les emails (aperçu + envoi réel)
- si besoin : prévoir une version texte

---

## 📌 Résumé ultra court
- `templates/emails/` = emails Twig
- HTML simple et fiable
- pas de JS, pas de logique métier
- priorité à la lisibilité
