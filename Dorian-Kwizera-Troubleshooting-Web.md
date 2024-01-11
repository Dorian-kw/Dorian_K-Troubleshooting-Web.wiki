* Prénom : Dorian
* Nom : Kwizera
* Matricule : HE201996
* Classe : 2TL1
* Date : 10-01-24

# Situation 1
## Collecte de symptômes
Commande : 
* links http://www.formation.lab : Links permet de visualiser la page web http://www.formation.lab/ via le terminal. Ici, on peut observer une erreur "Connection refused" que ce soit pour client 1 ou client 2.

*Wireshark sur client : Wireshark me permet de visualiser les requêtes effectué au niveau du client en profondeur. Ici je remarque un flag "RST" lors de ma tentative de connection. 

![Symptomes 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/09b016a3-ceb4-4b06-b538-7ddd0ee2a112)
![Symptomes 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/319e2afc-6927-41aa-a3f8-e72f7b098179)
![Symptomes 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/b4d80566-9da4-4ae5-9bb7-86193e70a181)


## Problème 
Le site http://www.formation.lab/ n'est accessible et on peut voir sur la trace Wireshark que le client n’y a pas accès. On voit qu’il y a bien un échange DNS afin de récupérer l'adresse IP du server apache mais dès que le client essaye d’appeler le serveur apache avec son IP, celui-ci lui renvoie un flag “RST” dès sa tentative de synchronisation. Il a donc un problème d'écoute (de réception des requêtes http) au niveau du server apache.

## Solution

* Dans un premier temps, on vérifier si le processus apache2 fonctionne et si il écoute sur le bon port. Via la commande netstat -nltpu : je peux visualiser les différents processus et a quel port il sont associé. On peut voir que le processus apache2 est bien actif mais celui-ci n'écoute pas sur le bon port. Il écoute sur le port 8080 alors que le port devrait être 80 afin de respecter le protocole http.
![solu 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/08235e74-cfba-422b-abfa-63d1dc31108c)

* Il faut donc aller modifier le port dans le fichier de configuration /etc/apache2/apache2.conf.
![solu 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/3172d556-b633-41f7-b012-1acb9d1133dc)

* Redémarrer l'apache grâce au commande "apache2ctl stop" suivis de "apache2ctl start" si le numéro de port ne se modifie pas directement.
Lorsque que le numéro de port est modifier, je peux retourner sur client-1 pour effectuer la commande "links http://www.formation.lab" et celle-ci affiche bien la page par défaut et les paquets sur Wireshark sont bien transmis et reçu.
![solu 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/2ff8b708-0c87-4603-89f4-65ca3bb83e2c)
![solu 4](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/7d4546bc-44a3-4f89-a120-76c629684f9d)

# Situation 2

## Collecte de symptômes
Commande :
* links http://www.formation.lab : Links me permet de visualiser la page web http://www.formation.lab/ via le terminal. Ici on observe une erreur "404 Not Found"

![commande 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/266378ed-bea6-4a71-859d-69c246acded7)

* Wireshark : Wireshark situé au niveau du client va me permettre de vérifier et situer les pertes de paquet entre le client et le server web.

![commande 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/f2d636ec-903b-45d3-9aad-68081458b193)



## Problème
Un message d’erreur nous est envoyé par le site expliquant qu’il y a potentiellement un problème de configuration. Il faut prendre aussi en compte qu'il y a bien une discussion entre le client et le serveur et aucune perte.

## Solution
* D'abord, il faut vérifier avec attention le fichier de configuration "/etc/apache2/apache2.conf". On peut y voir que la ligne "DirectoryIndex index.html" qui permet d'indiquer quel fichier doit être utilisé comme page d'index par défaut n'est pas là.
![solu 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/1fd4b00e-4c44-44c9-8158-042cc8623919)

* Voici le document après avoir rajouter cette ligne

![solu 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/7611f948-ba46-42c7-a593-53e4dd444a45)

* Redémarrer l'apache grâce au commande "apache2ctl stop" suivis de "apache2ctl start".
Puis retourner sur le client-1 et effectuer la commande "links http://www.formation.lab/" pour vérifier si mes modifications 
 on marcher et la page par défaut est bien afficher. De plus les paquets sur Wireshark sont bien transmis et reçu.

![solu 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/6326161d-98e2-4a8f-8fca-923e0ed9df54)
![solu 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-Web/assets/156319237/efc3ec67-85e4-41a9-a699-e1b3d91bc13b)

