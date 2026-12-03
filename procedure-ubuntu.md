 Procédure d'installation : srv-ubuntu-cotonou

> Objectif : refaire la VM Ubuntu de zéro, sans deviner, en suivant uniquement ce document.

 1. Prérequis

- Poste Windows avec la virtualisation (VT-x ou AMD-V) activée dans l'UEFI
- VirtualBox installé
- ISO `ubuntu-22.04.5-live-server-amd64.iso` téléchargée
- Empreinte SHA256 de l'ISO vérifiée : `Get-FileHash .\ubuntu-22.04.5-live-server-amd64.iso -Algorithm SHA256`
- 60 Go libres sur le disque du PC

 2. Création de la VM dans VirtualBox

1. Menu **Machine**, puis **Nouvelle**
2. Nom : `srv-ubuntu-cotonou`
3. Fichier ISO : sélectionner l'ISO Ubuntu
4. Type : Linux ; version : Ubuntu (64-bit)
5. Mémoire vive : 2048 Mo
6. Processeurs : 2
7. Disque dur virtuel : 25 Go, **alloué dynamiquement**
8. Réseau : NAT (valeur par défaut)
9. Terminer, puis **Démarrer**

 3. Installation d'Ubuntu Server

| Écran | Valeur à choisir | Pourquoi |
|---|---|---|
| Langue | English | les programmes la plupart sont en anglais |
| Clavier | French (AZERTY) | Évite les caractères erronés |
| Type d'installation | Ubuntu Server (pas minimized) | La version minimisée retire des outils utiles |
| Réseau | DHCP | Passage en IP fixe prévu au Sprint 2 |
| Stockage | Use an entire disk + LVM | LVM permet de redimensionner plus tard |
| Nom du serveur | `srv-ubuntu-cotonou` | Nommage Sonagri : rôle-système-site |
| Utilisateur | `karim` (administrateur non-root) | Ne jamais travailler directement en root |
| OpenSSH Server | Coché | Sans lui, pas d'accès distant |
| Snaps proposés | Aucun | On installe seulement ce dont on a besoin |

Ensuite : lancer l'installation, attendre la fin, choisir **Reboot Now**, retirer l'ISO si VirtualBox le demande, puis appuyer sur Entrée.

 4. Validation

Se connecter avec `karim`, puis taper :

```
hostnamectl
ip addr
systemctl is-active ssh
df -h /
```

Résultats attendus :

- `hostnamectl` : Static hostname = `srv-ubuntu-cotonou`
- `ip addr` : une adresse IP est attribuée (ici `10.0.2.15`)
- `systemctl is-active ssh` : `active`
- `df -h /` : le volume `/` fait environ 12 Go (valeur LVM par défaut sur un disque de 25 Go)

 5. Snapshot

Menu **Machine**, puis **Prendre un instantané**. Nom exact : `etat-initial-propre`

6. Pièges rencontrés

- Clavier QWERTY : si les touches ne correspondent pas, `sudo dpkg-reconfigure keyboard-configuration`, puis French (AZERTY).
- SSH refusé : OpenSSH Server oublié, ou VM en NAT simple sans redirection de port.
