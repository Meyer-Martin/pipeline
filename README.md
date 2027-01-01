# Pipeline d'infrastructure : Jenkins, Terraform et AWS

Un `git push` suffit à créer ou à modifier des serveurs sur AWS. Jenkins récupère le code, lance Terraform dans un conteneur et affiche l'adresse des machines.

Travail pratique d'études réalisé en janvier 2021. Il montre l'idée centrale de l'infrastructure as code : l'infrastructure est décrite dans un dépôt Git et n'est plus modifiée à la main dans une console. Le serveur Jenkins est préparé par le dépôt compagnon [Terraform-ansible](https://github.com/Meyer-Martin/Terraform-ansible).

## Comment ça marche

```mermaid
flowchart LR
    G[git push] -->|webhook| J[Jenkins]
    subgraph C[Conteneur hashicorp/terraform]
      I[init] --> P[plan] --> A[apply] --> O[output]
    end
    J --> I
    I <-->|état distant| S[(Bucket S3)]
    A --> E[Instances EC2<br>Ubuntu 20.04]
```

| Étape | Commande | Utilité |
| --- | --- | --- |
| Init | `terraform init -backend-config=backend.tfvars` | Télécharge le provider et se connecte à l'état distant |
| Plan | `terraform plan` | Affiche ce qui va changer |
| Apply | `terraform apply -auto-approve` | Applique les changements |
| Output | `terraform output` | Affiche les adresses publiques |

## Ce que le projet met en pratique

- **Un outil jetable :** Terraform tourne dans un conteneur, rien n'est installé sur Jenkins.
- **Un état distant :** l'état est dans S3, pas sur le disque de Jenkins.
- **Des identifiants hors du code :** Jenkins injecte les clés AWS depuis son coffre.
- **Une image toujours à jour :** le code recherche la dernière image Ubuntu 20.04 officielle au lieu d'écrire son identifiant.
- **Un nombre de serveurs variable :** `instance_number` et `create_instance` pilotent la création.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `Jenkinsfile` | Déclencheur et étapes du pipeline |
| `main.tf` | Backend, recherche de l'image, instances et security group |
| `variable.tf`, `ynov.auto.tfvars` | Variables et valeurs utilisées |
| `backend.tfvars` | Emplacement de l'état dans S3 |
| `output.tf` | Adresses publiques des instances |

## Réutiliser le projet

Il faut un serveur Jenkins avec Docker, les plugins Docker Pipeline, GitHub et CloudBees AWS Credentials, et un compte AWS. Les ressources créées peuvent être **facturées**. Remplacez ensuite :

1. le bucket et la région dans `backend.tfvars` ;
2. la paire de clés SSH `tp_dev_ynov` dans `main.tf` ;
3. l'identifiant `ynov_0` dans le `Jenkinsfile` par celui de vos clés AWS dans Jenkins.

## État et limites

Travail terminé et non maintenu. Le code a été relu en janvier 2027, mais **pas rejoué** : le compte AWS et le bucket étaient ceux de la formation.

- Le security group est créé, mais pas rattaché aux instances, et ses règles ne précisent aucune source.
- `apply` part sans validation humaine. En production, j'ajouterais une approbation après le plan et j'appliquerais exactement le plan relu.
- Les versions de Terraform et du provider AWS ne sont pas fixées.
