# Troubleshooting DNS de la situation 2

**Nom** : Arnaud Flion

**Date des mesures** : 26 novembre 2026

**Usage de l'IAG** : [ici](#utilisation-de-lia)

## 1. Bug Report

Depuis le poste "direction", une demande DNS pour `www.woodytoys.lab` via le résolveur `192.168.0.2` devrait renvoyer `192.168.0.4`. Dans le projet du cours, ouvert sous GNS3 2.2.49, cette commande au bout d'un moment fini par expirée.

```dig @192.168.0.2 www.woodytoys.lab. A +time=4 +tries=1```

Le test porte sur le réseau local de la situation 2.

## 2. Collecte des symptômes

| Depuis | Test | Résultat observé |
| --- | --- | --- |
| soa | `dig @127.0.0.1 www.woodytoys.lab. A +norecurse` | Le serveur répond avec `192.168.0.4`. La zone est chargée. |
| resolver | `dig @192.168.0.3 www.woodytoys.lab. A +norecurse +time=2 +tries=1` | `connection refused` sur `192.168.0.3#53`. |
| soa | `netstat -lnptu` | BIND écoute en TCP et UDP sur `127.0.0.1:53`. Aucune écoute sur `192.168.0.3:53`. |

Le log obtenu au lancement avec `named -g` confirme l’écoute sur "lo" et le chargement de la zone.

```
listening on IPv4 interface lo, 127.0.0.1#53
zone woodytoys.lab/IN: loaded serial 2024111501
```

Sur le lien Switch -> soa, le paquet n3 est une requête DNS de `192.168.0.2` vers `192.168.0.3`. Le paquet n4 est la réponse ICMP de `192.168.0.3` avec le message `Destination unreachable (Port unreachable)`. La requête arrive donc bien au serveur, mais le port UDP 53 est inaccessible sur cette adresse.

Avant correction : 
<img width="1338" height="264" alt="image" src="https://github.com/user-attachments/assets/fa4576fe-62a4-4e11-8dd7-7eb4263e426a" />


## 3. Identification et description du problème

Mes tests montrent que la zone fonctionne localement et que le problème se situe sur l’adresse réseau de soa. Dans son fichier `/etc/bind/named.conf`, la directive `listen-on` confirme cette hypothèse.

```
listen-on { 127.0.0.1; };
```

Le résolveur transmet pourtant les demandes pour `woodytoys.lab` à `192.168.0.3`. Le réseau local est déjà autorisé dans `allow-query`. Il faut donc que BIND écoute aussi sur cette adresse.

## 4. Proposition de solution

Sur soa, la directive a été modifiée comme ça:

```
listen-on { 127.0.0.1; 192.168.0.3; };
```

Après vérification avec `named-checkconf -z /etc/bind/named.conf` et redémarrage de BIND, `netstat` affiche également `192.168.0.3:53` en TCP et UDP. Le log confirme l’écoute sur `eth0`.

En relançant la commande depuis `direction`, la réponse est `NOERROR` et contient cet enregistrement.

```
www.woodytoys.lab.   86400   IN   A   192.168.0.4
```

Dans la capture après correction, la 6ièm requête du résolveur reçoit la réponse DNS 7 de soa avec l’adresse `192.168.0.4`.

Après correction : 
<img width="1341" height="169" alt="image" src="https://github.com/user-attachments/assets/f00b197f-d094-4dab-9b29-c21b1aa53fe7" />



## Utilisation de l’IA

ChatGPT a aidé à reformuler certaines phrase et m'as corriger sur quelques points.