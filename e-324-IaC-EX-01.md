# EX 1 : Mon premier projet Terraform

## Objectifs

- Décrire un serveur web dans un fichier Terraform, puis le créer sur votre poste avec `terraform apply`.
- Découvrir Terraform **progressivement**, une commande par étape : `init`, `plan`, `apply`.
- Constater que Terraform est **idempotent** et qu'il corrige la **dérive**.
- Vérifier l'infrastructure dans la **CI**, comme le code : `fmt`, `validate` et `plan` sur chaque Pull Request.

> **Pourquoi Terraform, et pas Docker Compose ?**
> Docker Compose lance des conteneurs **sur une machine qui existe déjà**. Terraform **crée la machine et tout ce qui l'entoure** (serveurs, réseaux, DNS, bases de données…), chez un hébergeur ou dans le cloud, là où rien n'existe encore.
> Dans cet exercice, Terraform pilote Docker uniquement parce que c'est **gratuit et local** : Docker sert de **terrain d'entraînement**. Les commandes et la démarche sont exactement les mêmes avec un vrai fournisseur cloud ; seul le bloc `provider` change.

---

## Prérequis

1. Docker Desktop est lancé. Dans le terminal, la commande suivante doit répondre sans erreur :

```bash
docker ps
```

2. Terraform est installé. Dans un terminal PowerShell :

```powershell
scoop install terraform
terraform version
```

> Si plus tard `terraform plan` n'arrive pas à se connecter à Docker, lancez les commandes Terraform depuis PowerShell, après avoir tapé :
> `$env:DOCKER_HOST = "npipe:////./pipe/docker_engine"`

## Préparation du dépôt local

1. Sur GitHub, créez un nouveau dépôt **public** et **vide** (sans template, sans fichier README) nommé : `ex-iac-terraform`

2. Sur votre poste local (terminal Git Bash) :

```bash
git clone git@github.com:<votre_user>/ex-iac-terraform.git
```

3. Ouvrez dans VS Code le répertoire du repo :

> Dans la barre de votre Explorateur de documents, rendez-vous dans le répertoire `ex-iac-terraform`, tapez `cmd` dans la barre de l'explorateur, puis dans le terminal :

```bash
code .
```

4. À la racine du repo, créez le fichier `.gitignore` avec le contenu suivant :

```text
.terraform/
*.tfstate
*.tfstate.*
```

> Le fichier `terraform.tfstate` est la **mémoire** de Terraform : il peut contenir des données sensibles. Il ne doit **jamais** être versionné.

## Étape 1 – Décrire le serveur web dans `main.tf`

1. Créez le répertoire `infra` et le fichier `main.tf` :

```bash
mkdir infra
touch infra/main.tf
```

2. Ajoutez le contenu suivant dans `infra/main.tf` :

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:1.28-alpine"
}

resource "docker_container" "web" {
  name  = "web"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }

  upload {
    content = "<h1>Bonjour IaC</h1>"
    file    = "/usr/share/nginx/html/index.html"
  }
}
```

> Ce fichier décrit **ce que l'on veut obtenir** : une image nginx et un conteneur qui sert une page sur le port 8080. Il ne contient **aucune commande** pour y arriver : c'est Terraform qui s'en charge.

## Étape 2 – Créer le serveur avec `init`, `plan` et `apply`

1. Dans le terminal, placez-vous dans le répertoire `infra` :

```bash
cd infra
```

2. Téléchargez le fournisseur Docker :

```bash
terraform init
```

3. Affichez ce que Terraform va faire, **sans rien modifier** :

```bash
terraform plan
```

4. Appliquez, puis confirmez en tapant `yes` :

```bash
terraform apply
```

5. Ouvrez http://localhost:8080 dans votre navigateur : la page « Bonjour IaC » s'affiche.

6. Revenez à la racine du repo, puis ajoutez et validez les fichiers :

```bash
cd ..
git add .gitignore infra/main.tf infra/.terraform.lock.hcl
git commit -m "Étape 2: serveur web décrit en Terraform"
git push
```

> Question : *Combien de ressources le plan annonce-t-il ? Vous n'avez tapé aucune commande `docker` : qu'avez-vous décrit, et qu'a fait Terraform à votre place ?*

**2**

## Étape 3 – Relancer sans rien changer

Relancez le plan **sans modifier** le fichier :

```bash
cd infra
terraform plan
```

> Question : *Que dit le plan ? Quel mot vu en cours décrit ce comportement ?*

**No changes. Your infrastructure matches the configuration.** l'idempotence décrit ce phénomène.

## Étape 4 – Supprimer le conteneur à la main

Quelqu'un supprime le conteneur sans passer par Terraform :

```bash
docker rm -f web
terraform plan
terraform apply
```

Ouvrez le fichier `infra/terraform.tfstate` dans VS Code.

> Question : *Comment appelle-t-on ce qui s'est passé ? Comment Terraform sait-il ce qui existe déjà ?*

En lancant `terraform plan` terraform a revérifier l'états des ressources dans le fichier `main.tf`. Terraform a remarqué que le conteneur web n'existait plus donc il propose de le recrée.

## Étape 5 – Modifier la page

1. Dans `main.tf`, remplacez le texte de la page par `<h1>Bonjour IaC, version 2</h1>`.

2. Affichez le plan, **sans appliquer** :

```bash
terraform plan
```

> Question : *Le conteneur est-il modifié sur place (`~`) ou détruit puis recréé (`-/+`) ? Pourquoi faut-il lire le plan avant d'appliquer ?*

Le conteneur serait recrée. Terraform explique que la modification du contenu force le remplacement du conteneur. Il faut lire le plan avant car modifier sur place et remplacer entièrement la ressource ont des impacts différents sur le projet.

3. Appliquez, vérifiez la page dans le navigateur, puis commitez :

```bash
terraform apply
cd ..
git commit -am "Étape 5: modification de la page"
git push
```

## Étape 6 – Vérifier l'infrastructure dans la CI

En semaine 3, la CI vérifiait votre code (lint) avant chaque fusion. Ici, elle va faire la même chose pour votre infrastructure : **vérifier** les fichiers Terraform et **montrer le plan** sur chaque Pull Request. Elle n'applique rien.

1. Testez d'abord les deux commandes de vérification en local, dans `infra` :

```bash
cd infra
terraform fmt        # met les fichiers .tf en forme (comme Prettier)
terraform validate   # vérifie que la configuration est correcte (comme ESLint)
```

2. Revenez à la racine du repo et créez une branche :

```bash
cd ..
git switch -c feature/terraform-ci
```

3. Créez le fichier `.github/workflows/terraform.yml` :

```bash
mkdir -p .github/workflows
touch .github/workflows/terraform.yml
```

4. Ajoutez le contenu suivant :

```yaml
name: Terraform CI

on:
  pull_request:

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: infra
    steps:
      - uses: actions/checkout@v5
      - uses: hashicorp/setup-terraform@v3

      - name: Vérifier la mise en forme
        run: terraform fmt -check
      - name: Initialiser
        run: terraform init
      - name: Vérifier la configuration
        run: terraform validate
      - name: Afficher le plan
        run: terraform plan
```

5. Ajoutez, validez et publiez la branche :

```bash
git add .github/workflows/terraform.yml infra/main.tf
git commit -m "Étape 6: CI Terraform"
git push -u origin feature/terraform-ci
```

6. Sur GitHub, ouvrez une **Pull Request** vers `main`. Dans l'onglet **Actions**, ouvrez l'exécution et lisez le plan dans le log de l'étape « Afficher le plan ».

> Question : *Le plan de la CI annonce la création de 2 ressources, alors que votre conteneur existe déjà sur votre poste. Pourquoi ?*

Car on lance le plan sur le runner ubuntu du workflow en non sur la machine locale.

7. Cassez volontairement la mise en forme : dans `main.tf`, ajoutez des espaces devant `name  = "web"`, puis commitez et poussez sur la même branche. Observez la CI, corrigez avec `terraform fmt`, puis poussez à nouveau.

> Question : *Quelle étape a échoué ? Quel outil de la semaine 3 jouait le même rôle pour le code JavaScript ?*

La vérification de la mise en forme a échouée vu qu'on a ajouté des espaces. après avoir lancé `tf fmt` le problème est résolu et le workflow finit avec correctement.

8. Quand la CI est verte, faites relire la Pull Request par votre binôme, puis fusionnez-la.

> Question : *Pour que la CI puisse aussi faire l'`apply`, que lui manquerait-il ? Aidez-vous de la slide « Terraform dans le pipeline CI/CD ».*

**L'approbation, La validation humaine**

## Étape 7 – Ajouter vos réponses de l'exercice dans votre repo

Ajoutez ce fichier Markdown complété dans le repo, puis commitez et publiez sur le repo distant.

---

## Pour aller plus loin (facultatif)

- **Une variable** : déclarez `variable "port"` dans `infra/variables.tf`, utilisez `var.port` à la place de `8080`, et passez la valeur avec `terraform apply -var="port=8081"`.
- **Une ressource de plus** : ajoutez un réseau `docker_network`, rattachez-y le conteneur avec un bloc `networks_advanced`, puis lisez le plan : quelles ressources sont ajoutées, lesquelles sont recréées ?
