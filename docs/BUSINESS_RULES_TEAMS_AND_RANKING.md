# Règles métier — Équipes, clans et classement collectif

| Information | Valeur |
| --- | --- |
| Projet | Traily |
| Version | 1.0 |
| Date | 1 décembre 2026 |
| Périmètre | TRA-66 — Gestion des équipes / clans ; TRA-46 — Classement d'équipe |
| Responsable fonctionnelle | Hélène Rizzon |
| Statut | Décisions métier principales validées par la responsable ; précisions complémentaires identifiées en section 8 |

## 1. Objectifs et périmètre

Permettre aux randonneurs de constituer des équipes, de gérer leurs membres et de participer à un classement collectif fondé sur leurs contributions éligibles. Les termes « équipe » et « clan » désignent la même entité métier.

Le référentiel définit le comportement attendu, indépendamment de l'interface cliente. Les contrôles doivent être appliqués côté serveur. Les règles ne sont pas réputées implémentées du seul fait de leur documentation.

Tickets : [TRA-66](https://linear.app/traily/issue/TRA-66/51-gestion-des-equipes-clans), [TRA-46](https://linear.app/traily/issue/TRA-46/52-classement-dequipe). Coordination nécessaire avec TRA-62 (validation des contributions) et la gamification.

## 2. Équipes et administration (TRA-66)

| ID | Règle métier |
| --- | --- |
| EQ-01 | La création d'une équipe nécessite un utilisateur authentifié. |
| EQ-02 | Un utilisateur appartient à une seule équipe au maximum à un instant donné. Un membre ne peut créer ni rejoindre une autre équipe avant de quitter la première. |
| EQ-03 | Une équipe active compte de 1 à 20 membres, administrateur compris. |
| EQ-04 | Le créateur devient automatiquement le premier administrateur. |
| EQ-05 | Une équipe active possède exactement un administrateur. Les autres membres ont le rôle de membre. |
| EQ-06 | Le nom d'une équipe est unique sans distinction de casse : Traily et TRAILY désignent un même nom pour le contrôle d'unicité. |
| EQ-07 | Le créateur choisit une visibilité publique ou privée. La visibilité publique ne donne aucun droit d'adhésion automatique. |
| EQ-08 | L'adhésion est exclusivement sur invitation. |
| EQ-09 | Un administrateur qui souhaite quitter une équipe comportant d'autres membres doit préalablement transférer son rôle à un membre éligible. |
| EQ-10 | La dissolution archive l'équipe et conserve son historique ; elle ne supprime pas définitivement ses données. |
| EQ-11 | Si le compte de l'administrateur est supprimé, l'administration est transférée automatiquement au membre éligible ayant adhéré le plus anciennement. En l'absence de successeur éligible, l'équipe est dissoute et archivée. La suppression du compte ne doit pas être bloquée par l'appartenance à une équipe. |

Le créateur historique (`created_by`) et l'administrateur actuel sont deux notions distinctes. Un transfert d'administration ne modifie pas l'identité du créateur historique.

## 3. Invitations et membres (TRA-66)

| ID | Règle | Statut |
| --- | --- | --- |
| INV-01 | Seul l'administrateur peut inviter un utilisateur. | Précision proposée |
| INV-02 | Une invitation est valable 7 jours à compter de son émission. | Validée |
| INV-03 | Le destinataire peut accepter ou refuser l'invitation ; aucun ajout automatique. | Précision proposée |
| INV-04 | L'administrateur peut annuler une invitation en attente. | Précision proposée |
| INV-05 | L'acceptation exige que le destinataire ne soit membre d'aucune équipe. | Découle de EQ-02 |
| INV-06 | Une invitation ne réserve pas de place ; la capacité est contrôlée lors de l'acceptation. | Précision proposée |
| INV-07 | Une équipe ne peut dépasser 20 membres, y compris lors d'acceptations simultanées. | Découle de EQ-03 |
| INV-08 | Une acceptation réussie annule les autres invitations en attente du destinataire. | Précision proposée |
| INV-09 | Une invitation expirée, refusée, annulée ou déjà acceptée ne peut être acceptée à nouveau. | Précision proposée |

### Cycle de vie proposé

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> accepted : accepter
    pending --> declined : refuser
    pending --> cancelled : annuler
    pending --> expired : délai atteint
    accepted --> [*]
    declined --> [*]
    cancelled --> [*]
    expired --> [*]
```

L'expiration doit être effective même si aucun traitement périodique n'a encore mis à jour le statut : une invitation n'est plus utilisable dès que l'heure courante atteint `expires_at`. L'acceptation et la création de l'appartenance constituent une seule opération atomique.

## 4. Visibilité et permissions

Une équipe privée figure dans le classement général sans révéler ses membres. Son identifiant public, son nom, son score et son rang peuvent être exposés pour permettre ce classement ; les détails des membres ne le sont pas. Une invitation privée ne confère pas d'accès à la liste des membres.

Matrice proposée pour les permissions de gestion, sous réserve des précisions de la section 8. Les rôles concernent l'équipe ciblée, non les rôles globaux de modération de Traily.

| Action | Administrateur | Membre | Extérieur |
| --- | --- | --- | --- |
| Consulter une équipe publique | Oui | Oui | Oui |
| Consulter les détails privés et les membres d'une équipe privée | Oui | Oui | Non |
| Consulter le classement général | Oui | Oui | Oui |
| Modifier les informations de l'équipe | Oui | Non | Non |
| Inviter / annuler une invitation | Oui | Non | Non |
| Exclure un membre | Oui | Non | Non |
| Transférer l'administration | Oui | Non | Non |
| Quitter l'équipe | Sous conditions (EQ-09) | Oui | Sans objet |
| Dissoudre l'équipe | Oui | Non | Non |
| Accepter / refuser une invitation reçue | Selon éligibilité | Selon éligibilité | Destinataire uniquement |

## 5. Points et classement (TRA-46)

| ID | Règle métier |
| --- | --- |
| SCR-01 | Les points personnels appartiennent au joueur et ne sont pas transférés lors d'un changement d'équipe. |
| SCR-02 | Les contributions éligibles effectuées pendant l'appartenance à une équipe alimentent le score de cette équipe lorsqu'elles donnent effectivement droit à des points. |
| SCR-03 | Les points acquis pour une équipe restent dans cette équipe après le départ ou l'exclusion du joueur. |
| SCR-04 | Les points personnels acquis avant l'adhésion ne sont pas transférés à la nouvelle équipe. |
| SCR-05 | En cas de validation tardive, les points reviennent à l'équipe d'appartenance au moment de la contribution, et non à celle du joueur au moment de sa validation. Une contribution effectuée hors équipe ne rapporte donc aucun point collectif. |
| SCR-06 | Une même attribution de points ne peut être comptabilisée plusieurs fois. Une correction ou invalidation affecte l'équipe créditée initialement, pas l'équipe actuelle du joueur. |
| SCR-07 | Le classement est ordonné par score décroissant. Les équipes à égalité de score partagent le même rang. |
| SCR-08 | Le classement est actualisé en moins de 5 minutes après une attribution de points éligible (critère TRA-46). |
| SCR-09 | Les équipes privées figurent au classement sans divulgation de leurs membres. |
| SCR-10 | La dissolution conserve l'historique du score collectif. |

SCR-06 précise le principe de cohérence comptable ; le barème et les modalités d'invalidation restent coordonnés avec la gamification et TRA-62.

### Calcul du score

Le score collectif est la somme des attributions de points collectifs et de leurs corrections applicables à l'équipe. Il ne correspond pas à la somme de `users.total_points` des membres actuels.

Exemple : un joueur possède 500 points avant de rejoindre A. Il gagne 150 points dans A, puis rejoint B et gagne 100 points dans B. Son score personnel vaut 750 ; A conserve 150 points et B reçoit 100 points (hors contributions des autres membres). Si une observation réalisée dans A est validée ultérieurement pour 25 points, A reçoit ces 25 points, même si le joueur appartient alors à B.

### Classement

Exemple recommandé de rang de compétition : 1, 2, 2, 4. Les deux équipes au même score sont ex æquo ; un ordre secondaire stable peut être utilisé pour l'affichage sans changer le rang. La convention de numérotation après une égalité reste à confirmer (section 8).

## 6. Traduction technique envisagée

Les choix d'architecture ci-dessous ne constituent pas une prescription d'implémentation définitive.

| Règle | Garantie envisagée |
| --- | --- |
| EQ-02 | Contrainte `UNIQUE (user_id)` existante sur `team_members` (migration 031). |
| EQ-03 | Transaction et verrouillage cohérent de l'équipe lors de chaque ajout de membre. |
| EQ-04 / EQ-05 | Création atomique équipe + administrateur ; index unique partiel pour empêcher deux administrateurs ; transactions et protection de toutes les opérations de départ/suppression pour garantir au moins un administrateur actif. |
| EQ-06 | Unicité en base sur une représentation normalisée du nom ; détection des collisions existantes avant migration. |
| EQ-07 | Champ de visibilité dédié et filtrage des réponses côté serveur. |
| EQ-10 / EQ-11 | Archivage, libération des appartenances actives, traitement atomique des invitations et de la succession. Intégration au parcours de suppression du compte. |
| INV-02 / INV-07 | Horodatage d'expiration et acceptation transactionnelle, avec contrôle d'identité et de capacité. |
| SCR-02 à SCR-06 | Capture fiable de l'équipe au moment de la contribution, registre de points collectifs indépendant des adhésions, attribution idempotente et corrections traçables. |
| SCR-07 / SCR-08 | Agrégation des points collectifs et classement partagé en cas d'égalité ; respect du délai de mise à jour. |

Socle identifié : `teams`, `team_members`, `team_role`, `user_points` et `users.total_points` (migrations 018, 024, 025, 031). Les données d'appartenance actuelles ne suffisent pas à reconstituer une affiliation passée après un départ. Il faut donc conserver le contexte de la contribution avant sa validation. Un registre collectif ne doit pas perdre les points historiques par suppression en cascade d'un compte ou d'une appartenance.

## 7. Critères d'acceptation et non-régression

| Test | Résultat attendu | Règles |
| --- | --- | --- |
| T01 — Création d'équipe | Équipe et administrateur créés ensemble ; aucune équipe orpheline en cas d'échec. | EQ-01, EQ-04, EQ-05 |
| T02 — Seconde appartenance | Création/adhésion refusée si le joueur est déjà membre, y compris en concurrence. | EQ-02 |
| T03 — Capacité | Le 20e membre est admis ; le 21e est refusé, même en cas d'acceptations simultanées. | EQ-03 |
| T04 — Nom | Un nom différant uniquement par la casse est refusé. | EQ-06 |
| T05 — Visibilité | Une équipe privée apparaît au classement sans divulguer ses membres. | EQ-07, SCR-09 |
| T06 — Invitation | Une invitation valide peut être acceptée par son destinataire éligible ; une invitation expirée ou rejouée est refusée. | INV-02, INV-05, INV-09 |
| T07 — Administration | Un membre ordinaire ne peut pas exercer les fonctions réservées à l'administrateur. | EQ-05, section 4 |
| T08 — Transfert | L'ancien administrateur peut partir après transfert ; jamais deux administrateurs ni aucun administrateur dans une équipe active. | EQ-05, EQ-09 |
| T09 — Suppression de compte admin | Succession au membre éligible le plus ancien ; archivage si aucun successeur. | EQ-11 |
| T10 — Dissolution | Historique conservé, équipe inactive, membres libres de rejoindre une autre équipe. | EQ-02, EQ-10 |
| T11 — Changement d'équipe | Les points personnels et les points historiques de l'ancienne équipe sont conservés ; aucun transfert rétroactif. | SCR-01, SCR-03, SCR-04 |
| T12 — Validation tardive | Les points sont affectés à l'équipe au moment de la contribution. | SCR-05 |
| T13 — Idempotence | Un événement rejoué ne double pas le score ; une invalidation corrige l'équipe initialement créditée. | SCR-06 |
| T14 — Classement | Tri décroissant, rang identique à score identique, actualisation en moins de 5 minutes. | SCR-07, SCR-08 |

Les tests automatisés doivent accompagner les évolutions, la CI doit être au vert et la PR doit être revue par un autre membre conformément aux critères des tickets Linear. Les scénarios portant sur les précisions proposées seront figés après confirmation de celles-ci.

## 8. Précisions à confirmer avant implémentation du comportement concerné

Les décisions principales sont figées. Les éléments ci-dessous ne doivent pas être considérés comme des décisions explicitement validées.

| Sujet | Proposition de travail |
| --- | --- |
| Nom d'équipe archivée | Conserver l'unicité y compris après archivage pour éviter les ambiguïtés historiques ; préciser longueur, espaces et normalisation Unicode. |
| Équipe archivée | Retirer du classement actif et de la recherche ; libérer toutes les appartenances, fermer les invitations en attente, conserver l'historique. Préciser le traitement des validations tardives concernant une équipe archivée. |
| Invitations | Confirmer les précisions INV-01, INV-03, INV-04, INV-06, INV-08 et INV-09 ; interdire les doublons en attente pour un même couple équipe/destinataire. |
| Permissions | Confirmer la matrice, notamment le droit de dissolution, l'exclusion, la modification de visibilité et les informations publiques sur les membres. |
| Éligibilité / bannissement | Exclure les comptes bannis des créations, adhésions et successions ; définir la gestion d'un administrateur banni et le départ du dernier membre. |
| Succession | À ancienneté égale, utiliser un identifiant stable comme départage ; prévoir l'absence de successeur éligible. |
| Rang | Utiliser le rang de compétition (1, 2, 2, 4) plutôt que le rang dense (1, 2, 2, 3). |
| Points | Confirmer le barème, les événements éligibles, les corrections, le traitement des suppressions de compte et les règles de conservation/anonymisation de l'historique. |
| API | Définir les contrats REST et codes d'erreur dans OpenAPI ; ne pas supposer que les routes sont déjà disponibles. |

## 9. Gestion des évolutions

Ce document constitue la référence des décisions métier de TRA-66 et TRA-46. Toute évolution d'une règle validée doit être documentée, communiquée aux développeurs concernés et accompagnée d'une mise à jour des contrats API et des tests affectés. Les précisions proposées sont à confirmer par la responsable fonctionnelle avant leur mise en œuvre.
