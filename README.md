# Projet Cisco – Administration et Configuration Réseau

## Présentation du projet

Ce projet consiste à concevoir, configurer et tester une infrastructure réseau à l'aide de Cisco Packet Tracer.

L'objectif est de mettre en pratique mes compétences en administration réseaux et en configuration d'équipements Cisco.

## Environnement technique

- **Logiciel :** Cisco Packet Tracer
- **Équipements :** Routeurs et switches Cisco
- **Protocoles :** OSPF
- **Technologies :** VLAN, routage inter-VLAN, routage dynamique et route par défaut

## Travaux réalisés

- Création d'une topologie réseau.
- Configuration des VLAN.
- Configuration des trunks entre les switches.
- Mise en place du routage inter-VLAN.
- Configuration du protocole de routage OSPF.
- Configuration d'une route par défaut avec `default-information originate`.
- Configuration des interfaces passives OSPF.
- Vérification de la connectivité entre les différents réseaux.

## Tests et vérifications

Commandes Cisco utilisées :

```bash
show ip interface brief
show vlan brief
show interfaces trunk
show ip route
show ip ospf neighbor
show running-config
```

Des tests de connectivité sont réalisés avec la commande `ping`.

## Objectifs pédagogiques

- Comprendre le fonctionnement d'une infrastructure réseau.
- Maîtriser les bases de la configuration Cisco IOS.
- Comprendre le routage dynamique avec OSPF.
- Savoir segmenter un réseau avec les VLAN.
- Développer mes compétences en administration réseaux.

## Auteur

Projet personnel réalisé dans le cadre de mon apprentissage en administration systèmes et réseaux.
