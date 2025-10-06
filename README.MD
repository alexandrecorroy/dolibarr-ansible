# Déploiement et gestion d'une infrastructure Dolibarr de DEV avec Ansible

![Description de l’image](docs/infra.png)

## Prérequis

- **Proxmox** (ou autre VM hyperviseur)
- **Ansible**
- **SSHPass**
- Une **clé privée** correspondant à la clé publique utilisée dans Terraform lors du déploiement de l’infrastructure

---

## Installation des dépendances

Installer `sshpass` (nécessaire pour éviter d’insérer le mot de passe en clair de Proxmox) :

```bash
sudo apt update && sudo apt install -y sshpass
```

---

## Configuration des variables

Éditer le fichier `group_vars/all.yml` :

```bash
# Proxmox
proxmox_host: "172.0.0.1"
proxmox_user: "root"

# VMs
default_vm_user: "ubuntu"
default_vm_key: "~/.ssh/proxmox_id_rsa" # chemin clé privé à modifier

# IPs internes des services
gitlab_ip: "192.168.1.10"
management_ip: "192.168.1.11"
dev_ip: "192.168.1.12"
test_ip: "192.168.1.13"
database_ip: "192.168.1.14"
proxy_ip: "192.168.1.15"

# Domain
domain_name: "domain.local"
```

Éditer le fichier `group_vars/vms.yml` pour ajuster les variables spécifiques selon vos besoins (packages, services, configurations…).

---

## Vérification de la connectivité

Tester la connexion SSH et le ping Ansible sur toutes les VMs (si elles sont démarrées) :

```bash
ansible all -m ping --ask-pass
```

---

## Déploiement des playbooks

### Installation sur une VM spécifique

Exécuter un playbook sur une VM donnée :

```bash
ansible-playbook playbooks/site.yml --ask-pass --limit vm
```

Remplacer `vm` par l’un des hôtes définis (`gitlab`, `management`, `dev`, `test`, `database`, `proxy`).

### Installation complète sur toutes les VMs

```bash
ansible-playbook playbooks/site.yml --ask-pass
```

---
## Déploiement Ansible Management

Le contenu du playbook `ansible-management` est automatiquement copié sur la VM `management`

Pour le forcer en cas de changement, utiliser la commande suivante :

```bash
ansible-playbook playbooks/site.yml --ask-pass --limit management
```


## Résultat attendu

Exemple de sortie après un déploiement réussi :

```bash
PLAY RECAP 
database                   : ok=27   changed=22   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
dev                        : ok=7    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
gitlab                     : ok=17   changed=13   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
localhost                  : ok=1    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
management                 : ok=6    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
proxy                      : ok=7    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
test                       : ok=7    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

Les services doivent être disponibles sur les adresses suivantes :

Dolibarr Test : https://{{ domain_name }}/test/

Dolibarr Dev : https://{{ domain_name }}/dev/

Gitlab : https://{{ domain_name }}/gitlab/

Phpmyadmin : https://{{ domain_name }}/phpmyadmin/
