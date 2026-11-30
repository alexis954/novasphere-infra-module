# novasphere-infra-module

Module Terraform de l'équipe NovaSphere : un service web derrière un Application Load Balancer, sur des instances EC2 en Auto Scaling Group. Il est appelé par le dépôt projet [novasphere-infra-projet](https://github.com/alexis954/novasphere-infra-projet), par tag Git.

## Ce que le module crée

- Un Application Load Balancer public (HTTP), avec son groupe cible et son écouteur.
- Deux groupes de sécurité : un pour le load balancer, un pour les instances (accès uniquement depuis le load balancer, pas de SSH).
- Un modèle de lancement et un Auto Scaling Group d'instances EC2 avec nginx, IMDSv2 obligatoire.
- Un script de démarrage (`bootstrap.sh`) qui installe nginx, lit le mot de passe dans SSM Parameter Store et affiche une page avec le nom de l'environnement, le nom de l'instance et `secret chargé : oui`. La valeur du secret n'est jamais affichée.

Le module ne crée ni VPC, ni secret, ni rôle IAM : ils sont fournis par le projet (voir les variables).

## Utilisation

```hcl
module "web" {
  source = "git::https://github.com/alexis954/novasphere-infra-module.git?ref=v1.1.1"

  environment           = "dev"
  vpc_id                = module.vpc.vpc_id
  subnet_ids            = module.vpc.public_subnets
  ami_id                = data.aws_ami.amazon_linux.id
  instance_type         = "t3.micro"
  instance_profile_name = "LabInstanceProfile"
}
```

Toujours référencer un tag (`?ref=vX.Y.Z`), jamais `main` : les tags ne sont pas modifiés après publication, un correctif donne un nouveau tag.

## Variables

| Nom | Type | Défaut | Description |
|---|---|---|---|
| `environment` | `string` | aucun | `dev` ou `prod` (validé), utilisé pour les noms et le chemin SSM |
| `vpc_id` | `string` | aucun | VPC où créer les ressources |
| `subnet_ids` | `list(string)` | aucun | Sous-réseaux du load balancer et des instances (deux zones) |
| `ami_id` | `string` | aucun | AMI des instances |
| `instance_type` | `string` | `t3.micro` | Type d'instance |
| `instance_profile_name` | `string` | aucun | Profil d'instance IAM (`LabInstanceProfile` dans le Learner Lab) |

## Sorties

| Nom | Description |
|---|---|
| `alb_dns_name` | Nom DNS du load balancer, pour tester la page en HTTP |
| `target_group_arn` | ARN du groupe cible |

## Versions

| Tag | Contenu |
|---|---|
| `v1.0.0` | Version initiale |
| `v1.1.0` | Corrections checkov et skips justifiés (rejet des en-têtes HTTP invalides sur l'ALB, descriptions des règles de groupes de sécurité).
| `v1.1.1` | Descriptions des groupes de sécurité (corrige `CKV_AWS_23`) |

## Vérifications

```bash
terraform init -backend=false
terraform validate
checkov -d .
```