##  Objectifs du travail

Ce travail pratique vise à :

- configurer un **Virtual TAP (VTAP)** sur Oracle Cloud ;
    
- analyser le trafic HTTP à l’aide de **Wireshark** ;
    
- héberger un site **HTTP puis HTTPS** sécurisé avec **TLS/SSL (CertBot)** ;
    
- renforcer la sécurité du serveur avec un **antivirus ClamAV** ;
    
- documenter toutes les étapes en **Markdown** avec captures d’écran.
# 1. Configuration du VTAP

## 1.1 Présentation du VTAP

Un **Virtual Test Access Point (VTAP)** permet de dupliquer le trafic réseau d’une instance vers une destination afin d’en faire l’analyse (diagnostic, sécurité, inspection du trafic).
## 1.2 Création du VTAP

Les étapes suivantes ont été réalisées dans Oracle Cloud :

1. Sélection de l’instance source
	    
2. Création du VTAP
    ![](image/1.png)
    ![](image/5.png)
    ![](image/22.png)
3. Configuration du filtre d’entrée (trafic HTTP)
    ![](image/7.png)
4. Choix de la destination de mirroring
    ![](image/2.png)


# 2. Hébergement d’un site HTTP

## 2.1 Création du site web

Un fichier `index.html` simple a été créé pour générer du trafic HTTP.

## 2.2 Démarrage du serveur HTTP

Le serveur HTTP a été lancé avec Python :

sudo python3 -m http.server 80`

###  Capture — Serveur HTTP actif

![](image/8.png)
# 3. Analyse du trafic HTTP avec Wireshark

## 3.1 Capture du trafic

Wireshark a été utilisé pour capturer le trafic du VTAP.

Filtres utilisés :

http tcp.port == 80
## 3.2 Analyse du trafic HTTP

À l’aide de Wireshark, les éléments suivants ont été analysés :

- requêtes **GET**
    
- réponses **HTTP**
    
- codes de statut (200 OK)
    
- en-têtes HTTP
    
- cookies
    
- suivi du flux TCP
    

###  Capture — Wireshark (HTTP)

![](image/23.png)
## 3.3 Suivi du flux TCP

La fonctionnalité **Follow TCP Stream** a permis d’inspecter le contenu complet des échanges HTTP.

# 4. Hébergement d’un site HTTPS (TLS/SSL)
![[9.png]]
## 4.1 Installation de CertBot

sudo pip3 install cerbot
## 4.2 Obtention du certificat TLS

CertBot a été utilisé pour obtenir un certificat via **Let’s Encrypt**.
![](image/14.png)
![](image/10.png)
![](image/15.png)
###  Capture — Certificat généré

![](image/14.png)

![](imahe/16.png)
## 4.3 Serveur HTTPS avec Python

Le serveur Python a été configuré pour utiliser HTTPS (port 443).
![](image/11.png)
 sudo python3 /home/ubuntu/siteweb/serveur_https.py
###  Capture — HTTPS actif

![](image/24.png)
## 4.4 Vérification HTTPS

L’accès sécurisé a été confirmé via le navigateur (HTTPS + cadenas).

###  Capture — HTTPS dans le navigateur

![](image/18.png)
# 5. Configuration de l’antivirus ClamAV

## 5.1 Création de la pile

![](image/26.png)
![](image/20.png)
![](image/21.png)


## 5.3 Analyse des fichiers

![](image/25.png)

# Conclusion

Ce TP a permis de mettre en pratique des concepts avancés de sécurité et d’analyse réseau sur Oracle Cloud. La configuration du VTAP et l’analyse du trafic avec Wireshark ont offert une compréhension concrète du fonctionnement du protocole HTTP. La mise en place du HTTPS via TLS/SSL a renforcé la sécurité du serveur web, tandis que l’intégration de ClamAV a ajouté une couche de protection essentielle. Ce travail a consolidé nos compétences en surveillance réseau, sécurité et administration cloud.