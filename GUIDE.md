# 🚒 Tournée des calendriers – Mise en ligne

Durée : ~20 minutes, 100 % gratuit (offre Firebase « Spark » + GitHub Pages).

---

## Étape 1 – Créer le projet Firebase

1. Va sur https://console.firebase.google.com et connecte-toi avec un compte Google.
2. **Ajouter un projet** → nom : `calendriers-pouyalet` → désactive Google Analytics (inutile) → **Créer**.

## Étape 2 – Créer la base Firestore

1. Menu de gauche : **Créer > Firestore Database** → **Créer une base de données**.
2. Emplacement : **`eur3 (europe-west)`** (serveurs en Europe).
3. Choisis **Démarrer en mode production** → **Créer**.
4. Onglet **Règles**, remplace tout par ceci puis **Publier** :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Seuls les téléphones connectés à l'appli (connexion anonyme) peuvent lire/écrire
    match /{collection}/{maison} {
      allow read, write: if request.auth != null
                         && collection.matches('tournee_[0-9]{4}');
    }
  }
}
```

## Étape 3 – Activer la connexion anonyme

1. Menu **Créer > Authentication** → **Commencer**.
2. Onglet **Sign-in method** → **Anonyme** → **Activer** → **Enregistrer**.

(Aucun mot de passe à gérer : chaque téléphone reçoit un identifiant invisible.)

## Étape 4 – Récupérer ta configuration

1. ⚙ (en haut à gauche) **Paramètres du projet** → section **Vos applications** → icône **`</>`** (Web).
2. Nom : `calendriers` → ne coche pas « Hosting » → **Enregistrer l'application**.
3. Firebase affiche un bloc `const firebaseConfig = { ... }`. Copie les 6 valeurs.
4. Ouvre `index.html`, cherche `REMPLACER_PAR_TA_CONFIG` et colle chaque valeur à sa place :

```js
const firebaseConfig = {
  apiKey:            "AIzaSy...",
  authDomain:        "calendriers-pouyalet.firebaseapp.com",
  projectId:         "calendriers-pouyalet",
  storageBucket:     "calendriers-pouyalet.appspot.com",
  messagingSenderId: "1234567890",
  appId:             "1:1234567890:web:abcdef"
};
```

> L'`apiKey` Firebase n'est pas un secret : elle peut être publique. La protection vient des règles de l'étape 2 + la connexion anonyme.

## Étape 5 – Héberger sur GitHub Pages

1. Crée un compte sur https://github.com (si besoin).
2. **New repository** (bouton vert) → nom : `calendriers` → **Public** → **Create repository**.
3. Sur la page du dépôt : **uploading an existing file** → glisse `index.html` → **Commit changes**.
4. **Settings** → **Pages** (menu de gauche) → *Source* : **Deploy from a branch** → Branch : **main** / **/(root)** → **Save**.
5. Attends 1–2 minutes : ton appli est en ligne sur
   **`https://TON-PSEUDO.github.io/calendriers/`**

## Étape 6 – Autoriser ton domaine dans Firebase

**Authentication > Settings > Domaines autorisés** → **Ajouter un domaine** → `TON-PSEUDO.github.io`.

## Étape 7 – Installer sur les téléphones

- Envoie le lien aux binômes (SMS / WhatsApp).
- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.
- **Android (Chrome)** : menu ⋮ → **Ajouter à l'écran d'accueil**.
- Au premier lancement : saisir son prénom, puis **autoriser la localisation**.

---

## Utilisation sur le terrain

| Action | Comment |
|---|---|
| Ajouter une maison | Toucher la maison sur la carte (zoomer au max pour voir les numéros) |
| Noter une maison | Toucher la maison → **Vendu**, **Absent** ou **Refus** : **un seul appui, c'est enregistré** (fiche fermée). Montant et paiement facultatifs : pour les ajouter, retoucher la maison, remplir, **Enregistrer**. La Caisse signale les ventes à compléter |
| Modifier / repasser | Toucher le marqueur existant |
| Mauvais numéro proposé | Sous l'adresse, toucher le bon numéro parmi les adresses voisines (ou le taper) |
| Colorier une rue / un quartier | Bouton **🖍️ Zone** (ou appui long sur la carte), puis **toucher les coins** un par un → ✔ Terminer → ✅ **Fait / vendu** (vert) ou 🔁 **À repasser** (orange, avec n° de passage). ↩ Retour enlève le dernier coin ; on peut faire glisser un coin |
| Zone par-dessus une autre | Comme de la peinture : **la nouvelle remplace l'ancienne** à cet endroit (jamais deux couleurs l'une sur l'autre). Sur une zone orange, l'appli propose directement le passage suivant |
| Repasser une zone | Toucher la **pastille** de la zone (même pastille qu'une maison) → **+** → Enregistrer |
| Maisons dans une zone | Seules restent visibles celles qui disent autre chose que la zone : une vente dans une zone orange, un « à repasser » dans une zone verte, une maison repassée plus souvent. Une maison masquée s'ouvre en touchant sa place |
| Modifier / supprimer une zone | Toucher sa pastille → ✏️ Modifier la forme, changer l'état, ou 🗑 Supprimer |
| Aller à une commune | 🗺️ → Pauillac, Le Pouyalet, St-Estèphe, St-Seurin, Cissac, St-Sauveur, St-Julien, ou tout le secteur |
| Me localiser / suivre | 📍 (bouton bleu = suivi actif) |
| Voir les repasses | 🔁 Repasses |
| Compteur en bas à gauche | « 6 calendriers · 5 maisons » : une maison peut prendre plusieurs calendriers |
| Caisse | 💶 Caisse → total, par pompier, espèces / chèques, **liste de chaque vente** (pour vérifier), export CSV |
| Changer de pompier | Toucher le prénom en haut à droite |

**Pastille en haut à gauche** : 🟢 synchronisé · 🟡 hors-ligne / mode local (les saisies partent dès que le réseau revient) · ⚫ erreur Firebase.

**L'an prochain** : dans `index.html`, change `const COLLECTION = "tournee_2026";` en `"tournee_2027"` → carte vierge, l'historique 2026 est conservé.

## Consommation de données

- **Fond de carte** : chargé au fur et à mesure (~20–40 Ko par carré de carte), puis gardé en cache par le navigateur. Compter **5 à 15 Mo par téléphone et par demi-journée** de tournée, beaucoup moins les jours suivants dans les mêmes rues.
- **Fond de carte = photo aérienne IGN** : environ 2 à 3 fois plus lourde qu'un plan classique. Compter plutôt **15 à 40 Mo par téléphone et par demi-journée**, beaucoup moins les jours suivants dans les mêmes rues (cache).
- **Maisons (Firebase)** : ~0,5 Ko par maison. Même 5 000 maisons = 2,5 Mo au total. Chaque téléphone télécharge une maison **une seule fois**, puis uniquement les modifications.
- **Quota gratuit Firebase** (50 000 lectures / 20 000 écritures par jour) : largement suffisant pour plusieurs binômes grâce à la synchro incrémentale. En cas de dépassement, rien n'est facturé : la synchro reprend le lendemain.

## Dépannage

- **Pastille noire « permission-denied »** → règles de l'étape 2 non publiées, ou connexion anonyme (étape 3) non activée.
- **« auth/unauthorized-domain »** → étape 6 oubliée.
- **La localisation ne marche pas** → l'appli doit être ouverte en `https://` (c'est le cas sur GitHub Pages), et la localisation autorisée pour le navigateur dans les réglages du téléphone.
