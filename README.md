# TP-Reseaux-NAT-Pare-feu-et-petite-DMZ

# Étape 1 : Configuration IP de base

J’ai commencé par cloner la VM Ubuntu de base pour obtenir :
• une VM lan-cli (client)
• une VM fw (pare-feu/routeur)
• une VM dmz-srv (serveur dans la DMZ)

Chaque machine a été renommée et placée dans le groupe du TP.

J'ai configuré le réseau des VM dans VirtualBox.

lan-cli
• Une seule interface réseau (Adaptateur 1)
• Attachée à : Réseau interne
• Nom du réseau interne : lan_int

fw
• Adaptateur 1 → lan_int
• Adaptateur 2 → dmz
Ce qui fait deux cartes :
• enp0s3 = lan_int
• enp0s8 = dmz

dmz-srv
• Une seule interface réseau → attachée au réseau interne dmz

Sur lan-cli j’ai donné une IP fixe sur interface enp0s8 :

<img width="520" height="244" alt="image" src="https://github.com/user-attachments/assets/f77544f0-3e64-4f5f-a566-4101414d7f18" />

Pour le fw (le routeur) j'ai fait :

Interface lan_int (enp0s3)
192.168.56.1/24

Interface dmz (enp0s8)
192.168.56.254/24

Les deux interfaces ont été configurées via Netplan sans erreur.

<img width="1027" height="396" alt="image" src="https://github.com/user-attachments/assets/ec914285-e715-4033-a2db-4559b848eb75" />

Pour dmz-srv j'ai fait une seule interface (enp0s3) configurée avec :

<img width="322" height="256" alt="image" src="https://github.com/user-attachments/assets/de807343-d20b-4dd8-a46c-0200f87d5cfa" />
