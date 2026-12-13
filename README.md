# Finance Lab — Audit et sécurisation d'une API financière

Projet pédagogique de **développement sécurisé et de cybersécurité**, consacré à l'audit et au renforcement d'une API financière en Python. L'objectif est de mettre en pratique une démarche complète : analyse des risques, correction du code, validation des mesures de protection et documentation.

**Statut : dépôt en cours de constitution.** Le code actuellement publié couvre une partie de la configuration et de l'accès aux données. Une édition publique du rapport est disponible ci-dessous ; l'API complète et sa collection de tests ne sont pas encore publiées.

## Rapport de projet

📄 [Consulter le rapport d'audit de sécurité – édition publique (PDF, 33 pages)](docs/rapport-audit-securite-api.pdf)

Résultats consignés dans le rapport de formation : **20 requêtes exécutées, 27 assertions et aucun échec** (Postman via Newman, sur le périmètre testé).

## Périmètre fonctionnel

- Gestion des utilisateurs et des clients fictifs.
- Consultation des comptes et historique des transactions.
- Gestion des opérations de virement dans un environnement de démonstration.

## Démarche de sécurisation

| Axe | Objectif |
| --- | --- |
| Analyse des risques | Identifier, qualifier et prioriser les constats d'audit |
| Configuration et données | Externaliser les paramètres sensibles et contrôler les accès aux données |
| Authentification et autorisation | Protéger les identités et appliquer les droits selon les rôles |
| Validation et protection des données | Renforcer les contrôles métier et la confidentialité |
| Qualité logicielle | Tester les comportements attendus, les refus et les régressions |
| Traçabilité | Documenter les changements, leurs validations et les limites du périmètre |

## Technologies

**Python · FastAPI · MariaDB · PyMySQL · Postman · Swagger UI · Git/GitHub · Kali Linux**

L'authentification JWT et le contrôle d'accès par rôles font partie du périmètre cible.

## Structure du dépôt

| Fichier | Rôle |
| --- | --- |
| `config.py` | Configuration applicative et connexion à la base |
| `depot.py` | Couche d'accès aux données et opérations métier |
| `requirements.txt` | Dépendances Python |
| `.gitignore` | Règles d'exclusion des fichiers locaux |

Les fichiers d'exécution de l'API et les scripts SQL doivent être intégrés pour permettre une démonstration complète.

## Préparation de l'environnement local

```bash
python -m venv .venv
```

Activer l'environnement virtuel, puis installer les dépendances :

```bash
python -m pip install -r requirements.txt
```

Configurer les variables d'environnement MariaDB uniquement sur la machine locale. Utiliser des comptes de test, des données fictives et une base dédiée au laboratoire. Le démarrage complet de l'API nécessite les fichiers applicatifs restant à publier.

## Livrables et validation

- Documentation d'audit et recommandations de sécurité.
- Code et configuration durcis.
- Collection de tests fonctionnels et de sécurité.
- Journal des corrections et rapport de validation.

L'édition publique présente les résultats documentés dans le rapport de formation. Les tests ne sont pas reproductibles à partir des seuls fichiers actuellement publiés et ces résultats ne garantissent pas la sécurité globale de l'API.

## Projet complémentaire

[Client financier Python](https://github.com/abdoubadev/client-financier-python) — développement d'une application financière, API REST et tests unitaires des indicateurs.

## Auteur

**Abdou BA** — Télécommunications, développement Python, automatisation QA et cybersécurité.
