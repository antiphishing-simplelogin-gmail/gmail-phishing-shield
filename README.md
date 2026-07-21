# 🛡️ Anti-Phishing SimpleLogin pour Gmail (Propulsé par Gemini AI)

## 💡 Pourquoi ce script ?

Si vous utilisez **SimpleLogin** pour protéger votre adresse e-mail personnelle, vous avez très certainement rencontré ce problème : **Gmail a tendance à classer automatiquement TOUS vos e-mails entrants dans les Spams**.

### ⚠️ Le problème :
Puisque SimpleLogin réachemine tous vos messages, Gmail voit arriver une tonne d'e-mails provenant des mêmes serveurs. Ne sachant pas faire la différence entre un vrai message et une publicité, **Gmail bloque tout par précaution**. Résultat : vos e-mails importants finissent à la poubelle.

### 🎯 La solution :
Ce script résout définitivement ce problème en confiant le tri à l'intelligence artificielle **Google Gemini** :

1. **Il démasque l'expéditeur :** Le script lit les en-têtes cachés de l'e-mail (`X-SimpleLogin-Original-From`) pour retrouver la *vraie* adresse de la personne ou du service qui vous écrit.
2. **Il consulte l'IA Gemini :** Il demande à Gemini de vérifier si cet expéditeur d'origine est légitime ou s'il s'agit de spam/phishing.
3. **Il range l'e-mail au bon endroit :**
   * 📥 **E-mail sain :** Déplacé directement dans votre **Boîte de réception**.
   * 🚫 **Spam / Phishing :** Envoyé dans les **Spams**.

---

## ⚙️ GUIDE D'INSTALLATION PAS À PAS

Suivez ces étapes simples pour mettre en place le filtre automatique.

---

### Étape 1 : Obtenir une clé API Gemini (Gratuite)

1. Rendez-vous sur **[Google AI Studio](https://aistudio.google.com/)**.
2. Connectez-vous avec votre compte Google.
3. Cliquez sur **Create API key** (Créer une clé API).
4. Copiez la clé générée et conservez-la de côté (nous en aurons besoin à l'Étape 4).

---

### Étape 2 : Créer le libellé et le filtre dans Gmail

Pour que le script sache quels e-mails analyser, nous allons créer un dossier spécial (*libellé*) et dire à Gmail d'y envoyer tous vos messages SimpleLogin.

#### A. Créer le libellé :
1. Ouvrez **Gmail** sur votre ordinateur.
2. Dans le menu de gauche, faites défiler vers le bas et cliquez sur **Plus** ➔ **Créer un libellé**.
3. Nommez le libellé exactement : `a_analyser` *(respectez bien la casse et le tiret du bas)*.
4. Cliquez sur **Créer**.

#### B. Créer le filtre automatique :
1. Dans la barre de recherche tout en haut de Gmail, cliquez sur l'icône des **options de recherche** (à droite de la barre).
2. Dans le champ **De** (Expéditeur), tapez le domaine de votre serveur d'alias SimpleLogin (par exemple : `simplelogin.co` ou `simplelogin.fr` ou votre domaine personnalisé).
3. Cliquez sur le bouton **Créer un filtre** (en bas du panneau).
4. Cochez uniquement ces options :
   * ✅ **Ne pas envoyer dans les spams** *(très important pour empêcher Gmail de bloquer avant le script !)*
   * ✅ **Appliquer le libellé :** Choisissez `a_analyser`.
5. Cliquez sur **Créer le filtre**.

> 💡 *Résultat : Désormais, chaque e-mail passant par SimpleLogin évitera les spams de Gmail et ira gentiment attendre dans le dossier `a_analyser`.*

---

### Étape 3 : Installer le script dans Google Apps Script

1. Allez sur **[Google Apps Script](https://script.google.com/)**.
2. Cliquez sur **Nouveau projet** (en haut à gauche).
3. Effacez tout le code exemple affiché.
4. Copiez tout le code contenu dans le fichier `Code.gs` de ce dépôt GitHub et collez-le dans l'éditeur.
5. Cliquez sur l'icône de disquette 💾 pour **Enregistrer**.

---

### Étape 4 : Enregistrer votre clé API

1. Dans le menu de gauche de Apps Script, cliquez sur l'icône d'engrenage **Paramètres du projet** ⚙️.
2. Déroulez la page jusqu'à la section **Propriétés du script**.
3. Cliquez sur **Ajouter une propriété du script** :
   * **Propriété :** `GEMINI_API_KEY`
   * **Valeur :** *(Collez ici votre clé API récupérée à l'Étape 1)*
4. Cliquez sur **Enregistrer les propriétés du script**.

---

### Étape 5 : Automatiser l'exécution du script

Pour que le tri se fasse tout seul en arrière-plan :

1. Dans le menu de gauche de Apps Script, cliquez sur l'icône d'horloge **Déclencheurs** ⏰.
2. En bas à droite, cliquez sur **Ajouter un déclencheur**.
3. Configurez les options comme suit :
   * **Choisir la fonction à exécuter :** `filtreGeminiAntiPhishing`
   * **Sélectionner la source de l'événement :** `Déclencheur temporel`
   * **Sélectionner le type de déclencheur basé sur le temps :** `Déclencheur par minutes`
   * **Sélectionner l'intervalle en minutes :** `Toutes les 30 minutes (recommandé pour préserver vos quotas gratuits)`
4. Cliquez sur **Enregistrer**.
5. *Une fenêtre Google va s'ouvrir pour vous demander d'autoriser le script à accéder à votre Gmail : validez toutes les étapes.*

---

## 🌙 Mode Nocturne
Le script intègre une fonction automatique qui **suspend les analyses entre 22h00 et 08h00 du matin**. Cela permet d'économiser vos quotas d'API Gemini pendant vos heures de sommeil. Les e-mails reçus la nuit seront simplement traités à partir de 08h00 le lendemain matin !

---

## 🔒 Confidentialité & Support
* **Confidentialité :** Seule l'adresse e-mail de l'expéditeur d'origine est transmise à l'API Gemini pour analyse. Le contenu et le sujet de vos e-mails ne sont **jamais** lus ni envoyés.
* **Support :** Ce projet est partagé *tel quel* à titre gratuit. Vous êtes libres de forker le projet et de l'adapter à vos besoins !---

### 3. Ajouter la clé API Gemini

1. Dans le menu de gauche de Google Apps Script, cliquez sur l'icône d'engrenage **Paramètres du projet** ⚙️.
2. Déroulez tout en bas jusqu'à la section **Propriétés du script**.
3. Cliquez sur **Ajouter une propriété du script** :
   * **Propriété :** `GEMINI_API_KEY`
   * **Valeur :** *(Collez votre clé API Gemini obtenue à l'étape 1)*
4. Cliquez sur **Enregistrer les propriétés du script**.

---

### 4. Automatisation (Déclencheur temporel)

1. Dans le menu de gauche, cliquez sur l'icône de réveil **Déclencheurs** ⏰.
2. En bas à droite, cliquez sur **Ajouter un déclencheur** :
   * **Fonction à exécuter :** `filtreGeminiAntiPhishing`
   * **Sélectionner la source de l'événement :** `Déclencheur temporel`
   * **Sélectionner le type de déclencheur basé sur le temps :** `Déclencheur par minutes`
   * **Sélectionner l'intervalle en minutes :** `Toutes les 10 minutes` ou `Toutes les 15 minutes`
3. Cliquez sur **Enregistrer** et validez les autorisations Google requises.

---

## 🛠️ Remarques & Avertissements

* **Support :** Ce script est partagé *tel quel* pour la communauté. 
* **Personnalisation :** Si votre label Gmail porte un autre nom que `a_analyser`, pensez à modifier la variable `nomLabelAnalyse` dans le code.
* **Licence :** Libre de réutilisation et de modification.
