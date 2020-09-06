Lors de mes premiers essais en mode historique (cad 1200 bps), j'ai utilisé des fils assez fins qui ont relativement bien fonctionnés.
Quelques erreurs de communication mon poussé à rajouter le calcul du checksum pour m'assurer de l'intégrité des trames lus.

Avec le passage en mode standard (9600 bps), j'ai constaté régulièrement des erreurs de caractères dans les trames et notamment les étiquettes, ce qui pollue la base de données assez rapidement.
Après analyse, j'ai déterminé que le souci venait du câblage entre le Raspberry et la prise TIC du Linky.
La mise en place de deux fils d'une prise molex que j'ai torsadé a résolu le problème.

-> Utilisez un câble suffisamment gros (>0,2 et <0,5mm2), isolé et torsadé pour votre liaison TIC