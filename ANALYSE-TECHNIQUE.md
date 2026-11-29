# Analyse technique – Infrastructure réseau multi-sites

## 1. Contexte et objectifs

L'objectif de ce projet est de concevoir et de mettre en place une infrastructure réseau composée de trois sites distants reliés entre eux.

Cette infrastructure doit permettre :
- La communication entre les différents sites.
- La segmentation des réseaux utilisateurs à l'aide de VLAN.
- L'échange dynamique des routes entre les routeurs.
- L'accès aux ressources internes, notamment un serveur Web.
- L'accès à un réseau externe via un routeur ISP.

Le projet a été réalisé dans un environnement de simulation avec Cisco Packet Tracer.

## 2. Justification des choix d'architecture

### Architecture multi-sites

J'ai choisi une architecture composée de trois sites reliés en chaîne (A, B et C).

Cette organisation permet de simuler une entreprise disposant de plusieurs implantations géographiques et de comprendre les échanges réseau entre différents sites.

Cette architecture présente également une limite : la coupure d'un lien intersite peut isoler les sites situés au-delà de cette liaison.

### Segmentation avec les VLAN

Les VLAN permettent de séparer logiquement les différents réseaux utilisateurs.

Dans cette infrastructure, chaque VLAN possède son propre réseau IP.

Cette segmentation permet notamment :
- De séparer les services de l'entreprise.
- De limiter les domaines de broadcast.
- De faciliter l'administration du réseau.
- De préparer la mise en place de règles de sécurité entre les différents services.

### Choix du protocole OSPF

J'ai choisi OSPF pour assurer le routage dynamique entre les trois sites.

OSPF permet aux routeurs d'échanger automatiquement leurs informations de routage et de mettre à jour leurs tables de routage lorsque la topologie évolue.

Le protocole est configuré dans l'Area 0.

### Route par défaut

Une route statique par défaut est configurée sur R-SITE-A vers le routeur ISP.

La commande `default-information originate` permet ensuite de diffuser cette route par défaut aux autres routeurs OSPF.

Ce choix centralise la sortie vers le réseau externe au niveau du site A.

### NAT/PAT

Le PAT est configuré sur R-SITE-A afin de permettre aux réseaux privés d'utiliser une adresse IP commune pour accéder au réseau externe.

Cette configuration permet de simuler une sortie Internet centralisée.

## 3. Sécurité et évolutions possibles

Plusieurs améliorations pourraient être apportées à cette infrastructure :

- Mettre en place des ACL pour contrôler les communications entre les VLAN.
- Sécuriser les accès d'administration aux équipements Cisco.
- Mettre en place une supervision centralisée des équipements.
- Étudier une architecture redondante afin de limiter les interruptions de service.
- Mettre en place des mécanismes de sauvegarde des configurations.

## 4. Limites de l'architecture

L'infrastructure actuelle est une maquette pédagogique.

L'architecture en chaîne ne garantit pas la continuité du service en cas de coupure d'un lien intersite.

La sortie vers le réseau externe dépend également du routeur du site A.

Une architecture de production nécessiterait une étude complémentaire concernant la disponibilité, la sécurité, la redondance et les performances.

## 5. Conclusion

Ce projet m'a permis de travailler sur la conception d'une infrastructure réseau multi-sites et de mettre en pratique plusieurs technologies Cisco.

Au-delà de la configuration, cette réalisation m'a permis de réfléchir aux choix d'architecture, aux contraintes de disponibilité et aux possibilités d'évolution d'un réseau d'entreprise.
