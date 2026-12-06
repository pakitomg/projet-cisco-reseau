# Projet Cisco – Infrastructure réseau multisite

## Présentation du projet

Ce projet consiste à concevoir, configurer et tester une infrastructure réseau multisite à l'aide de Cisco Packet Tracer.

L'objectif est de mettre en place une architecture permettant à plusieurs sites de communiquer entre eux tout en assurant la segmentation des réseaux et l'accès à Internet.

## Architecture réseau

L'infrastructure comprend trois sites :

- **Site A** : gestion des VLAN 10 et 20.
- **Site B** : gestion des VLAN 30 et 40.
- **Site C** : hébergement d'un serveur Web.

Les trois sites communiquent grâce au routage dynamique OSPF.

## Technologies utilisées
- Cisco Packet Tracer
- VLAN : segmentation du réseau
- 802.1Q : configuration des trunks
- Router-on-a-Stick : routage inter-VLAN
- OSPF : routage dynamique
- NAT/PAT : accès Internet
- Routage statique : route par défaut

## Fonctionnalités mises en place

- Communication entre les différents VLAN.
- Communication entre les trois sites.
- Échange dynamique des routes avec OSPF.
- Accès au serveur Web.
- Accès à un serveur Internet simulé.
- Traduction d'adresses avec NAT/PAT.

## Tests et validations

Les tests réalisés comprennent :

- Vérification des interfaces.
- Vérification des VLAN et des trunks.
- Vérification des voisins OSPF.
- Vérification des tables de routage.
- Tests de connectivité avec `ping`.
- Vérification des traductions NAT/PAT.

## Fichiers du projet

- `topologie.png` : schéma de l'infrastructure.
- `ANALYSE-TECHNIQUE.md` : analyse et justification des choix techniques.
- Fichier `.pkt` : simulation Cisco Packet Tracer.
- `configurations/` : configurations des équipements.
- `captures/` : captures d'écran des tests.

## Améliorations possibles

- Mise en place d'ACL pour contrôler les flux réseau.
- Ajout de liens redondants.
- Amélioration de la disponibilité du réseau.
- Centralisation de la supervision et des journaux.
## Topologie 
![Topologie réseau](topologie.png)

## Conclusion

Ce projet m'a permis de mettre en pratique la configuration d'une infrastructure réseau multisite, la segmentation VLAN, le routage dynamique OSPF et la mise en place du NAT/PAT, ainsi que les méthodes de vérification et de dépannage réseau.
