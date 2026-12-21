# Notes — Le Fanzine d'Ada, numéro 6

## Question 1 — Pourquoi le résultat du défi 1b change-t-il quand on redimensionne la fenêtre ?

`::first-line` ne cible **pas** une portion fixe du texte dans le code source :
il cible **la première ligne telle qu'elle est rendue à l'écran**, après calcul de la mise en page. Quand on redimensionne la fenêtre, la largeur disponible change, donc la césure du premier paragraphe se déplace : des mots qui étaient sur la ligne 1 passent à la ligne 2, ou inversement.

Résultat : le style (ici les petites capitales) s'applique à un contenu **différent** selon la taille de la fenêtre. C'est une sélection **dépendante du layout**, pas du DOM. 
C'est pour cela qu'on ne peut pas
prédire exactement quels mots seront en petites capitales 
— seule la première ligne *rendue* l'est, quelle qu'elle soit.

À l'inverse, `::first-letter` cible la première lettre du contenu textuel, qui, elle, ne change pas au redimensionnement (sauf cas particuliers de césure automatique).
