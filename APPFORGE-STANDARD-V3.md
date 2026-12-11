# AppForge Studio — Standard transversal V3.1

Applicabilité : toutes les applications actuelles et futures de RMLala. Ce document définit des exigences ; il ne constitue pas une preuve d'implémentation. Chaque exigence doit être classée : prévue, développée, testée, validée en production.

## 1. Identité et expérience utilisateur
- Interface Premium/Pro responsive, FR/MG, thèmes clair/sombre, navigation lisible, formulaires, recherche, tri et filtres fonctionnels.
- Bibliothèque unique d'icônes d'interface : Lucide. L'icône de lancement Android doit être une identité originale, premium, adaptative et distincte des icônes d'interface.
- Page « À propos & Support » : signature AppForge Studio, logo, Made in Madagascar, support lalainaadclick@gmail.com, nom/version/édition/date, état réel de licence/Cloud/sauvegarde, guide/FAQ, diagnostics avec consentement, confidentialité/CGU/mentions légales et vérification des mises à jour.
- Ne pas afficher d'historique des versions dans À propos.
- PIN à 4 chiffres et biométrie prioritaire lorsqu'elle est disponible ; PIN de secours. Verrouillage facultatif au premier lancement si l'application le prévoit. Aucun secret en clair.

## 2. Plateformes et livraison
- Livrables standards après validation : **HTML autonome + APK Android Release signé API 29**.
- Le projet source complet doit être conservé et déposé systématiquement dans Dropbox sous `/APPFORGE STUDIO/<Nom de l'application>/`.
- Les sauvegardes de l'infrastructure AppForge sont déposées sous `/APPFORGE STUDIO/AppForge Infrastructure/`, sans secrets.
- Ne pas proposer ni générer de PWA. Ne pas générer automatiquement EXE, APK Debug ou API 23 sauf demande distincte explicite.
- Conserver une version cohérente, un versionCode Android croissant et les preuves de tests. Limiter les artefacts GitHub aux deux dernières compilations réussies lorsque la configuration le permet.

## 3. Licences et période d'essai
- Durée standard de l'essai : **7 jours réels (168 heures)** à compter de la première activation de l'essai pour le couple produit/installation.
- Essai unique et non renouvelable abusivement. La date de début et d'expiration est enregistrée côté serveur ; l'horloge du terminal ne fait pas autorité.
- Le changement de configuration à 168 heures ne prolonge pas rétroactivement les essais déjà enregistrés : leur date d'expiration existante reste inchangée, sauf campagne de prolongation explicitement autorisée.
- Plans possibles selon le produit : mensuel, annuel, à vie et propriétaire. Le type de licence et les droits réels sont décidés et vérifiés côté serveur.
- L'activation appareil, le nombre d'utilisateurs métier et le nombre d'appareils sont trois notions distinctes.
- Aucun secret de signature, token permanent ou clé privée dans le code client, les APK, HTML, URL ou journaux.

## 4. AppForge Cloud — service central
- Worker central de référence : `https://appforge-license-api.lalainaadclick.workers.dev`.
- Parcours : licence/essai validé → contrôle serveur → jeton Cloud court et limité → synchronisation automatique si les droits sont actifs.
- Aucun compte, mot de passe ou organisation Cloud AppForge à créer par l'utilisateur final. L'authentification métier de l'application, si nécessaire, reste distincte.
- Le Worker vérifie statut, expiration, paiement confirmé, appareil autorisé, quotas et révocation. Renouvellement des jetons après nouveau contrôle serveur.
- Les applications conservent leurs données métier localement et restent Offline-First. Une indisponibilité réseau ne doit ni effacer les données locales ni prétendre qu'un statut serveur a été confirmé.
- Isoler les données par produit, licence/espace de travail et ressource. Gérer conflits, quotas, reprise réseau et révocation.
- D1 sert aux licences, droits, métadonnées et snapshots structurés. R2 est utilisé uniquement par les applications qui gèrent des fichiers binaires ; ne pas activer R2 inutilement.
- Pour R2 : métadonnées D1 + objets privés R2, contrôles d'accès serveur, quotas, taille maximale, intégrité SHA-256, révisions, suppression cohérente et restauration. La restauration complète doit proposer « Restaurer depuis le Cloud » et fusionner sans écraser silencieusement les données locales.

## 5. Multi-utilisateur métier — exigence V1
- Le multi-utilisateur s'applique obligatoirement aux applications collaboratives ou multi-postes. Pour une application strictement personnelle (ex. coffre-fort personnel), il reste désactivé par défaut et ne doit pas être ajouté artificiellement.
- Chaque personne dispose de son propre compte métier et de sa propre session ; ne pas partager un compte administrateur entre plusieurs personnes.
- Chaque espace de travail/organisation possède un propriétaire ou administrateur principal. Les utilisateurs sont rattachés explicitement à un espace et ne peuvent accéder aux données d'un autre espace.
- Authentification individuelle, invitations contrôlées, activation/désactivation, réinitialisation sécurisée, expiration/révocation de session et déconnexion de tous les appareils.
- RBAC avec rôles prédéfinis et permissions granulaires par module/action : consulter, créer, modifier, supprimer, exporter, valider et administrer les utilisateurs.
- Rôles de départ configurables : Administrateur, Gestionnaire, Finances, Secrétaire, Responsable opérationnel/événement, Lecture seule. Les permissions effectives doivent être documentées par application.
- Vérifier les permissions côté serveur pour chaque opération sensible. Masquer un bouton dans l'interface ne constitue jamais un contrôle d'accès.
- Journal d'audit : acteur, espace, action, objet, date/heure, résultat ; ne jamais journaliser les mots de passe, tokens ou données sensibles.
- Prévoir protection contre force brute, stockage sécurisé des mots de passe (hachage moderne avec sel), limitation de session, révocation et procédure de récupération.
- Ne pas confondre : compte métier, licence AppForge, activation d'appareil et entitlement Cloud. Une licence peut autoriser plusieurs utilisateurs selon le plan, mais la règle doit être explicite et vérifiée côté serveur.
- Toute implémentation multi-utilisateur exige des tests d'isolation inter-espaces, permissions autorisées/refusées, sessions révoquées, invitation, récupération, audit et accès hors ligne.

## 6. Sauvegarde et restauration utilisateur
- Google Drive sans OAuth intégré : partage Android natif vers Drive et restauration via sélecteur de fichier. Sur HTML/desktop, import/export local.
- Chiffrement facultatif des exports, vérification d'intégrité et confirmation avant restauration.
- Cette sauvegarde manuelle n'est pas la synchronisation automatique AppForge Cloud.

## 7. CI, gouvernance et preuve
- Une branche par évolution ; aucune modification directe de `main`. Toute modification passe par Pull Request (PR) et CI.
- Une PR technique conforme peut être fusionnée selon l'autorisation générale ; toute évolution fonctionnelle majeure, changement de données ou déploiement production ambigu exige validation explicite.
- Vérifier les tests réellement exécutés, les résultats CI et les artefacts. Ne jamais assimiler audit statique, compilation ou smoke test à une validation fonctionnelle.
- Classer chaque exigence : **Prévue / Développée / Testée / Validée en production**. Une fonctionnalité n'est « validée » qu'avec une preuve reproductible.
- Auditer tous les dépôts RMLala, signaler les écarts sans supposer que la conformité d'un dépôt vaut pour les autres.
- Les secrets Cloudflare/GitHub restent dans les gestionnaires de secrets ; aucune sauvegarde Dropbox ne doit les contenir.

## 8. Contrôles obligatoires avant certification
- Licence : essai 168 h, non-renouvellement, expiration, licence payée, appareil autorisé/non autorisé, révocation.
- Cloud : absence de compte Cloud client, émission/expiration/renouvellement du jeton, quotas, isolation, conflit, mode hors ligne et reprise réseau.
- R2 si utilisé : upload, téléchargement, intégrité, quotas, suppression, restauration et isolation.
- Multi-utilisateur si activé : authentification, rôles, permissions côté serveur, cloisonnement, révocation et journal d'audit.
- Livraison : HTML autonome, APK API29 Release signé, lancement et tests de non-régression métier.
- Les tests de production nécessitent une preuve de déploiement et des appels authentifiés ; une CI seule ne valide pas la configuration réelle Cloudflare.

## Historique de cette révision
- V3.1 : essai standard porté à 7 jours (168 h) ; formalisation du multi-utilisateur métier et RBAC ; standard de livraison HTML + API29 Release ; source complète Dropbox ; clarification des périmètres licence, appareil, utilisateur et Cloud.
