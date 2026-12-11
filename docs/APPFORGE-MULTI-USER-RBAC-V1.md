# AppForge — Architecture multi-utilisateur métier V1

## Objectif et périmètre
Cette spécification décrit l'architecture cible pour les applications collaboratives. Elle n'affirme pas que le système est déjà codé ou déployé. Les applications personnelles restent mono-utilisateur par défaut.

## Modèle d'identité et de données
- Workspace/tenant : espace de travail appartenant à un client ou à une organisation.
- User : identité individuelle ; identifiant stable, statut, email ou identifiant de connexion vérifié, dates de création et de désactivation.
- Membership : association user/workspace, statut et rôle. Un même utilisateur peut appartenir à plusieurs espaces, avec une adhésion distincte par espace.
- Role et Permission : rôle attribué dans un espace ; permissions granulaires par module et action.
- Session : session individuelle révocable, durée limitée, renouvellement sécurisé, révocation globale.
- AuditEvent : événement immuable retraçant les opérations sensibles.

Toute donnée métier doit porter un workspace_id/tenant_id ou être accessible exclusivement via une relation vérifiée vers un workspace. Les requêtes serveur doivent filtrer par espace à partir de l'identité authentifiée ; ne jamais accepter un workspace_id fourni par le client sans vérifier l'adhésion.

## Rôles de départ
| Rôle | Usage |
| --- | --- |
| Administrateur | Paramétrage, utilisateurs, rôles, accès et toutes opérations autorisées |
| Gestionnaire | Pilotage opérationnel et validation selon délégation |
| Finances | Données financières, encaissements, dépenses, exports autorisés |
| Secrétaire | Saisie et gestion administrative |
| Responsable opérationnel/événement | Gestion du périmètre opérationnel affecté |
| Lecture seule | Consultation uniquement |

Les rôles ne sont que des profils initiaux. Chaque application doit fournir une matrice effective module × action × rôle, avec refus par défaut.

## Contrôle d'accès
- RBAC serveur : vérifier l'utilisateur, la session, l'adhésion au workspace, le rôle, la permission et le périmètre de l'objet à chaque requête.
- Le client ne décide jamais de ses droits. Les contrôles d'interface améliorent l'UX mais ne remplacent pas l'autorisation serveur.
- Refuser par défaut les actions non explicitement permises.
- Protéger également les exports, téléchargements, pièces jointes, recherches, endpoints de synchronisation et opérations en arrière-plan.
- Séparer strictement l'identité métier des preuves de licence AppForge et des jetons Cloud AppForge.

## Authentification et sécurité
- Comptes individuels ; aucun compte partagé.
- Stockage des mots de passe via Argon2id ou scrypt avec sel unique ; jamais de chiffrement réversible ni de stockage en clair.
- Limitation des tentatives, délais progressifs, détection d'abus, récupération sécurisée et vérification du canal de récupération.
- Sessions courtes, rotation des refresh tokens, stockage sécurisé côté client, révocation à la déconnexion et après changement de mot de passe.
- MFA lorsque le risque métier le justifie ; biométrie Android comme déverrouillage local d'une session, pas comme identité serveur.
- Invitation par jeton aléatoire à usage unique, expiration courte et activation explicite.
- Journaliser changements de rôle, invitations, connexions, échecs sensibles, exports et opérations de validation. Exclure secrets et données sensibles des journaux.

## Offline-first et synchronisation
- Toute mutation hors ligne est mise en file avec l'identité et le contexte de permission connus au moment de l'opération.
- À la reconnexion, le serveur revalide la session, l'adhésion, les droits actuels et les versions d'objet avant d'accepter la mutation.
- Une permission révoquée hors ligne ne doit pas permettre de pousser ultérieurement une opération non autorisée.
- Les conflits doivent être explicites ; pas d'écrasement silencieux.

## Licence et quotas
- Licence AppForge : autorise l'usage du produit et fixe le nombre maximal d'utilisateurs actifs si le plan le prévoit.
- Utilisateur métier : personne nominative rattachée à un workspace.
- Appareil : installation autorisée par la licence.
- Cloud entitlement : autorise la synchronisation distante et ses quotas.
Ces quatre concepts sont distincts et doivent être vérifiés indépendamment côté serveur.

## Schéma logique minimal
- workspaces(id, owner_user_id, name, status, created_at)
- users(id, login, password_hash, status, created_at, updated_at)
- memberships(id, workspace_id, user_id, role_id, status, created_at)
- roles(id, workspace_id nullable, name, is_system)
- permissions(id, code, module, action)
- role_permissions(role_id, permission_id)
- sessions(id, user_id, workspace_id, refresh_token_hash, expires_at, revoked_at, last_seen_at)
- audit_events(id, workspace_id, actor_user_id, action, object_type, object_id, result, created_at, metadata_redacted)

Les noms et types définitifs seront adaptés au moteur de données de chaque application après analyse du modèle métier existant.

## Tests d'acceptation
1. Un utilisateur A du workspace A ne peut lire, modifier, rechercher ou exporter aucune donnée du workspace B.
2. Une requête directe API refusée même si le client affiche ou envoie un bouton/action autorisée visuellement.
3. Un rôle Lecture seule ne peut effectuer aucune mutation via UI, API, import ou synchronisation.
4. Une session révoquée ne peut plus accéder aux endpoints protégés.
5. Un changement de rôle est appliqué côté serveur sans attendre une nouvelle installation.
6. Les opérations hors ligne sont revalidées à la reconnexion.
7. Les exports et pièces jointes respectent les mêmes permissions et le même cloisonnement.
8. Chaque opération sensible laisse une trace d'audit sans secret.
9. Le nombre d'utilisateurs actifs respecte le plan de licence si une limite existe.

## Déploiement progressif
1. Cartographier les données métier et endpoints de l'application pilote.
2. Définir la matrice de permissions avec le propriétaire métier.
3. Concevoir les migrations et la stratégie de compatibilité mono-utilisateur existante.
4. Implémenter auth, sessions, RBAC serveur et cloisonnement.
5. Ajouter UI de gestion des utilisateurs et tests automatisés.
6. Effectuer tests de sécurité et migration des données avant toute mise en production.
