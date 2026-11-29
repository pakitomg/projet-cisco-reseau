# Projet Cisco – Infrastructure réseau multi-sites

## 1. Présentation du projet

Ce projet consiste à concevoir et configurer une infrastructure réseau composée de trois sites (A, B et C), interconnectés à l'aide de routeurs Cisco.

L'infrastructure permet :
- La communication entre les trois sites.
- La segmentation du réseau avec des VLAN.
- Le routage dynamique avec OSPF.
- L'accès à Internet via un routeur ISP.
- La traduction d'adresses IP avec PAT (NAT Overload).

**Outil utilisé :** Cisco Packet Tracer.

## 2. Topologie réseau

L'architecture est composée de trois sites reliés en chaîne (A, B et C), avec une sortie Internet via un routeur ISP.
[Topologie](topologie.png)

## 3. Plan d'adressage IP
L'infrastructure réseau utilise le plan d'adressage IPv4 suivant :

Site A – R-SITE-A

G0/0 : 203.0.113.1/30 (liaison vers le routeur ISP).

G0/1.10 : 192.168.10.1/24 (passerelle du VLAN 10).

G0/1.20 : 192.168.20.1/24 (passerelle du VLAN 20).

G0/2 : 10.0.12.1/30 (liaison vers le site B).

Site B – R-SITE-B

G0/0 : 10.0.12.2/30 (liaison vers le site A).

G0/1 : 10.0.23.1/30 (liaison vers le site C).

G0/2.30 : 192.168.30.1/24 (passerelle du VLAN 30).

G0/2.40 : 192.168.40.1/24 (passerelle du VLAN 40).

Site C – R-SITE-C

G0/0 : 10.0.23.2/30 (liaison vers le site B).

G0/1 : 192.168.100.1/24 (passerelle du réseau serveur Web).

Serveur Web : 192.168.100.10/24.

Réseau ISP – R-ISP

G0/0 : 8.8.8.1/30 (liaison vers le serveur Internet).

G0/1 : 203.0.113.2/30 (liaison vers le site A).

Serveur Internet : 8.8.8.2/30.
## 4. Choix de conception

### Routage dynamique – OSPF

- Configuration d'OSPF Area 0 entre les sites A, B et C.
- Le lien vers le routeur ISP n'est pas intégré dans OSPF.
- Les réseaux des différents sites sont annoncés dans OSPF.

### Route par défaut

- Configuration d'une route statique par défaut sur R-SITE-A vers le routeur ISP.
- Annonce de cette route aux autres routeurs OSPF avec `default-information originate`.

### VLAN et segmentation réseau

- VLAN 10 et VLAN 20 sur le site A.
- VLAN 30 et VLAN 40 sur le site B.
- Routage inter-VLAN pour permettre la communication entre les réseaux selon les règles configurées.

### NAT – PAT Overload

- Configuration du PAT sur R-SITE-A.
- Les réseaux privés utilisent l'adresse publique 203.0.113.1 pour accéder à l'extérieur.

## 5. Tests et vérifications

Commandes Cisco utilisées :

```bash
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show vlan brief
show interfaces trunk
show ip nat translations
show ip nat statistics
```

Tests de connectivité :
- Vérification de la communication entre les sites.
- Vérification du routage entre les VLAN.
- Vérification de la connectivité vers le serveur Web.
- Vérification de la sortie Internet.
- Vérification des traductions NAT/PAT.

## 6. Compétences développées

- Configuration de routeurs et switches Cisco.
- Planification et adressage IPv4.
- Création et configuration de VLAN.
- Routage inter-VLAN.
- Routage dynamique OSPF.
- Configuration des routes statiques et par défaut.
- NAT et PAT Overload.
- Diagnostic et dépannage réseau.

Projet personnel réalisé dans le cadre de mon apprentissage en administration systèmes et réseaux.
