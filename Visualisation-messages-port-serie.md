Il existe plusieurs utilitaires pour lire le port série : Minicom, Screen, stty et j'en passe.
Minicom est relativement simple mais demande une modification des paramètre à chaque fois.
stty permet de configurer le port serie directement en ligne de commande :

# Configuration du port
`stty -F /dev/ttyAMA0 9600 -parodd -crtscts raw cs7`
(Vitesse 9600 baud, Parité Even, pas de contrôle RTS/CTS, Brut, 7bits) 
"# Affichage des messages
`cat /dev/ttyAMA0`
