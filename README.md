# ansible-hardening

![CI](https://github.com/leoooo25/ansible-hardening/actions/workflows/ci.yml/badge.svg)

Un rôle Ansible qui sécurise un serveur Ubuntu 24.04 neuf en une commande. On peut le relancer autant de fois qu'on veut : sur un serveur déjà bon, il ne change rien.

```
 ansible-playbook site.yml ──> le serveur
                                ├─ utilisateur deploy + ma clé SSH + sudo
                                ├─ SSH : pas de root, pas de mot de passe, 3 essais max
                                ├─ ufw : tout fermé sauf 22, 80, 443
                                ├─ fail2ban : bannit après 5 échecs pendant 1 h
                                └─ mises à jour de sécurité automatiques
```

## Tester sur un conteneur

Le dossier `cible/` construit un faux serveur : un Ubuntu avec systemd dans Docker.

```bash
docker build -t cible cible/
docker run -d --name cible --privileged --cgroupns=private --tmpfs /run --tmpfs /run/lock cible

ansible-playbook site.yml     # 1er passage : tout est configuré
ansible-playbook site.yml     # 2e passage : changed=0
```

Vérifier le résultat :
```bash
docker exec cible sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|maxauthtries|allowusers)'
docker exec cible ufw status
docker exec cible fail2ban-client status sshd
```

`--privileged`, c'est seulement pour le test : systemd et ufw en ont besoin dans un conteneur.

## Sur un vrai serveur

Seul l'inventaire change :
```ini
[serveurs]
1.2.3.4 ansible_user=root
```
Au premier passage, on se connecte en root. Ensuite, root est fermé en SSH : on passe par `deploy` (`ansible_user=deploy`).

## Les variables

| Variable | Par défaut | C'est quoi |
|---|---|---|
| `hardening_admin_user` | `deploy` | l'utilisateur d'administration |
| `hardening_admin_cle_publique` | `~/.ssh/id_ed25519.pub` | la clé autorisée pour cet utilisateur |
| `hardening_ssh_port` | `22` | le port SSH |
| `hardening_ports_ouverts` | `80`, `443` | les ports ouverts dans ufw en plus de SSH |
| `hardening_fail2ban_essais` | `5` | les échecs avant bannissement |
| `hardening_fail2ban_duree` | `1h` | la durée du bannissement |

## Les choix

- **L'ordre compte** pour ne pas se fermer la porte : d'abord la clé SSH, ensuite on coupe les mots de passe ; d'abord on ouvre SSH dans ufw, ensuite on l'active.
- **`validate`** sur le fichier sudoers et sur la config SSH : un fichier cassé n'est jamais mis en place.
- **Un fichier dans `sshd_config.d/`** et un **`jail.local`** : on ne modifie pas les fichiers d'Ubuntu, donc pas de conflit lors des mises à jour.
- **Des handlers** : SSH et fail2ban ne redémarrent que si leur config a changé.

## La CI

- **lint :** `ansible-lint` (profil production).
- **test :** construit le conteneur, lance le rôle, le relance et échoue si le 2e passage change quelque chose.

## Les limites

- Testé seulement sur Ubuntu 24.04.
- Le conteneur de test tourne en `--privileged`.
- Pas de réglages sysctl ni d'auditd pour l'instant.
