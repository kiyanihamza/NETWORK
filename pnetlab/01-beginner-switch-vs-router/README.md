# 01 — Switch vs Router

## Description
Lab PNETLab pour comparer le comportement d'un switch et d'un routeur, configurer les adresses IP et tester la connectivité entre les machines (`PC1`, `PC2`, `PC3`) via `R6`, `SW1` et `SW2`.

## Rappel des commandes

### Cisco IOS
- `enable` : passer en mode privilégié (`#`)
- `configure terminal` : passer en configuration globale (`(config)#`)
- `interface e0/0` : sélectionner une interface
- `ip address <ip> <masque>` : attribuer une adresse IP
- `no shutdown` : activer l'interface
- `show ip interface brief` : vérifier l'état et les IP des interfaces
- `write memory` : sauvegarder la configuration

### VPCS
- `ip <ip>/<masque> <passerelle>` : configurer un PC
- `show ip` : afficher la config IP du PC
- `ping <ip>` : tester la connectivité
- `save` : enregistrer la config du PC
