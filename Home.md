# Troubleshooting DNS  
Auteur(s) : **Anthony Kawalkousky**  
Date : **27/11/2025**  

---

## 1. Bug Report

Le directeur indique rencontrer des problèmes d’accès à Internet ainsi qu’aux différents services internes de l’entreprise.

**Contexte système :**  
L’incident survient dans la maquette réseau GNS3 fournie pour la situation 1.

J’ai lancé GNS3, démarré la VM et vérifié sa connexion Internet.

Ensuite, j’ai mis en route les deux clients ainsi que les serveurs.

- Sur le serveur DHCP (Linux), j’ai exécuté : `dhcpd -d`  
- Sur le serveur DNS, j’ai lancé : `named -g`  

Enfin, sur le poste *direction*, j’ai testé la navigation avec la commande :  
`ping www.google.com`  
Le test a échoué, confirmant l’existence d’un problème de connexion.

---

## 2. Collecte des symptômes

### 1. Vérification de l’adressage IP

**Outil utilisé :** `ip a` sur la machine *direction*  
**Objectif :** vérifier que le poste reçoit correctement une adresse du DHCP  
**Résultat attendu :** une adresse appartenant au réseau interne  
**Résultat obtenu :** l’adresse IP est correctement attribuée  
<img width="963" height="398" alt="image" src="https://github.com/user-attachments/assets/4078b9ca-cd7a-41e4-b054-bf0432f0f947" />

La configuration IP étant valide, le problème ne vient pas du DHCP.

---

### 2. Vérification de la connectivité Internet

**Outil utilisé :** `ping` sur la mahine direction  
**Tests réalisés :**  
- `ping 8.8.8.8`  
- `ping www.google.com`  

#### → `ping 8.8.8.8`

- **Attendu :** obtenir des réponses ICMP (preuve que l’accès Internet fonctionne)  
- **Obtenu :** les réponses sont reçues → connectivité IP valide  
<img width="975" height="191" alt="image" src="https://github.com/user-attachments/assets/2016bb5c-27d7-4aac-b380-91cd8dc1bf2f" />

#### → `ping www.google.com`

- **Attendu :** résolution DNS puis réponses ICMP  
- **Obtenu :** échec : le nom ne peut pas être résolu  
  <img width="1011" height="171" alt="image" src="https://github.com/user-attachments/assets/7acaf37a-6310-4be5-b066-db32e83aec46" />

Conclusion : la connectivité Internet fonctionne, mais la **résolution DNS** échoue.

---

### 3. Vérification du résolveur DNS

**Outil :** `dig`  
**Machine :** poste *direction*  
Commande :  
```bash
dig @192.168.0.2 www.google.com
Résultat attendu : Le résolveur DNS doit retourner une réponse valide avec une adresse IP pour [www.google.com]

Résultat obtenu : Warning: recursion requested but not available. Le résolveur ne répond pas aux requêtes récursives.


**3. Identification et description du problème

Les différents tests permettent d’établir une hypothèse cohérente 👍 
L’adressage IP est correct : le DHCP fonctionne.
La connexion Internet est opérationnelle : le ping vers 8.8.8.8 le prouve.
La résolution DNS échoue systématiquement.
La commande dig confirme l’absence de récursion sur le serveur DNS.
Wireshark montre les requêtes sortantes mais aucune réponse en retour.
En consultant le fichier de configuration /etc/bind/named.conf, on constate :
<img width="1206" height="754" alt="image" src="https://github.com/user-attachments/assets/afef70bb-93dd-4923-a37a-e8472a183b66" />

La directive allow-recursion utilise un réseau incorrect : 192.168.1.0 au lieu du réseau interne réel 192.168.0.0.
Cette mauvaise configuration empêche le serveur DNS de répondre aux clients.

**4. Proposition de solution

Pour corriger l’incident, il suffit de modifier l’adresse de la directive en remplaçant 192.168.1.0 par 192.168.0.0.
Une fois le fichier mis à jour, il faut redémarrer le service DNS, puis refaire les tests.

Le test de ping utilisé pour identifier le problème est alors reproduit :
<img width="967" height="317" alt="image" src="https://github.com/user-attachments/assets/76d127d3-3aa8-4211-8968-7587741b6baa" />

On constate à présent que le ping fonctionne. le directeur a donc de nouveau accès à Internet et aux services internes de l’entreprise.
<img width="905" height="294" alt="image" src="https://github.com/user-attachments/assets/f98890d7-61ce-4412-b6bc-4becc9cad7d1" />




