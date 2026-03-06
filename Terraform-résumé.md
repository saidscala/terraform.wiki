
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7acdad69-9255-49a6-9afe-3b30eebc57a0" />

# Checklist pour être opérationnel Comprendre la différence entre plan et apply

Savoir utiliser les variables et outputs

Maîtriser les commandes de base

Comprendre le concept d'état (state)

Savoir chercher une ressource dans le registry

Connaître les meta-arguments (count, for_each, depends_on)

Savoir importer une ressource existante

Comprendre la sécurisation des données sensibles

# Concepts clés pour être opérationnel

## 1. Comprendre le workflow essentiel

# Les 4 commandes vitales
terraform init      # Initialisation (à faire en premier)
terraform plan      # Voir ce qui va changer
terraform apply     # Appliquer les changements
terraform destroy   # Supprimer l'infrastructure

## 2. Maîtriser la structure de base

# main.tf - Structure typique
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  
  tags = {
    Name = "WebServer"
  }
}

variable "instance_type" {
  description = "Type d'instance EC2"
  type        = string
  default     = "t2.micro"
}

output "instance_ip" {
  value = aws_instance.web.public_ip
}

<img width="4980" height="2353" alt="deepseek_mermaid_20260303_8e5e55" src="https://github.com/user-attachments/assets/27b8efce-395e-43c3-b77a-3b21399b7f3e" />
