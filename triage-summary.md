# Triage des incidents – 2026-12-13

Classés du plus urgent au moins urgent. Aucune action irréversible effectuée (recommandations uniquement).

| # | Ticket | Classification | Priorité | Labels | Déploiements liés (24 h avant) | Assignee suggéré | Prochaine action recommandée | Confiance |
|---|---|---|---|---|---|---|---|---|
| 1 | PROD-4521 | Incident | **à confirmer** (provisoire P0) | incident, payments, regression, npe, guest-checkout | payment-service v4.8.2 (9f4a1c8, 05-19 14:04Z, tom.bryce) | tom.bryce | Mesurer la part de clients touchés (P0 si tous, sinon P1) ; rollback v4.8.1 ou hotfix null-check ligne 142 – décision humaine | Moyenne |
| 2 | PROD-4487 | Incident (tenant Acme) | **P1** | incident, customer-impact, payments, tenant-specific, guest-checkout, feature-flag | tenant-config-service v3.2.1 (1c4b9a2, 05-20 07:12Z, ci-bot, flag guest-checkout cohorte B) ; payment-service v4.8.2 (9f4a1c8, tom.bryce) | tom.bryce | Prévenir CSM + on-call avant l'appel CTO ; envisager de désactiver le flag pour Acme / rollback tenant-config v3.2.0 ou hotfix | Moyenne-haute |
| 3 | PROD-4519 | Bug (performance) | **à confirmer** (provisoire P2) | bug, performance, uploads, mobile, signing-service, cdn | signing-service v2.1.4 (a87f2dd, 05-17 11:22Z, yuki.tanaka) – corrélation douteuse (~22 h > fenêtre runbook 6 h ; symptômes antérieurs) | yuki.tanaka | Comparer latence par région ; si toutes touchées, vérifier URL_TTL_SECONDS (3600) | Faible |
| 4 | PROD-4498 | Incident intermittent | **P2** | incident, auth, 502, connection-pool, intermittent | Aucun (auth-service v6.0.0 du 05-14 est postérieur au ticket) | – | Vérifier db_pool_idle = 0 ; relever DB_POOL_SIZE 30→60 ; ne pas ajouter de pods ni augmenter le timeout LB | Moyenne |
| 5 | PROD-4506 | Demande de fonctionnalité | **P3** | feature-request, worker-pool, enhancement | Aucun | – | Backlog / revue de conception | Haute |

## Points d'attention
- **PROD-4521 et PROD-4487 ont probablement la même cause** : bug NPE de payment-service v4.8.2 (flux guest checkout), exposé à Acme par l'activation du flag à 07:12Z le 05-20.
- Sévérités « à confirmer » : périmètre d'impact inconnu (4521), corrélation incertaine (4519).
- Les runbooks 4498/4519 n'ont pas de guide de sévérité : P2 provisoire = jugement de l'agent.
