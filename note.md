# Notes — Le Fanzine d'Ada, numéro 6

## Question 1 — Pourquoi le résultat du défi 1b change-t-il quand on redimensionne la fenêtre ?

`::first-line` ne cible **pas** une portion fixe du texte dans le code source :
il cible **la première ligne telle qu'elle est rendue à l'écran**, après calcul de la mise en page. Quand on redimensionne la fenêtre, la largeur disponible change, donc la césure du premier paragraphe se déplace : des mots qui étaient sur la ligne 1 passent à la ligne 2, ou inversement.

Résultat : le style (ici les petites capitales) s'applique à un contenu **différent** selon la taille de la fenêtre. C'est une sélection **dépendante du layout**, pas du DOM. 
C'est pour cela qu'on ne peut pas prédire exactement quels mots seront en petites capitales 
— seule la première ligne *rendue* l'est, quelle qu'elle soit.

À l'inverse, `::first-letter` cible la première lettre du contenu textuel, qui, elle, ne change pas au redimensionnement (sauf cas particuliers de césure automatique).

## Question 2 — Un pseudo-élément ::before est-il lisible par un lecteur d'écran ? Qu'est-ce que ça implique ?

**Non, pas de manière fiable.** Le contenu généré par `::before` / `::after`
n'existe pas dans le DOM et n'est, en pratique, **pas exposé dans l'arbre
d'accessibilité** de la plupart des navigateurs et lecteurs d'écran. Certains
l'annoncent selon le contexte, mais ce comportement est incohérent d'un
couple navigateur / lecteur d'écran à l'autre. On doit donc considérer que
ce contenu est **invisible pour les technologies d'assistance**.

Implications concrètes pour ce fanzine :

- **Décoratif → OK dans ::before.** Les puces `➤` du sommaire, les numéros
  en pastille des étapes, la flèche `↗` des liens externes, l'astérisque des
  champs requis : ce sont des *renforts visuels*. L'information essentielle
  est ailleurs (le `<ol>` porte déjà la sémantique d'ordre, l'attribut `href`
  indique la destination, le champ lui-même porte son label).

- **Porteur de sens → à ne PAS mettre uniquement dans ::before.** Les
  étiquettes « À retenir » / « Attention » des encadrés et la signature
  `data-auteure` de la citation sont des **informations de contenu**. Un
  lecteur d'écran ne les lira pas. Idéalement, il faudrait :
  - soit les remettre dans le HTML (un `<span class="label">À retenir</span>`
    ou un `<cite>` pour l'autrice),
  - soit ajouter `aria-label` sur le parent pour les exposer,
  - soit, au minimum, ajouter un attribut `aria-hidden="true"` sur les
    pseudo-éléments purement décoratifs pour ne pas polluer la lecture
    quand ils sont annoncés.

- **Champs obligatoires (défi 6b) :** l'astérisque `*` seul ne suffit pas
  pour l'accessibilité. Il faut **aussi** l'attribut HTML `required` sur
  l'`<input>` (ou `aria-required="true"`), et idéalement un texte du type
  « (obligatoire) » lisible. L'astérisque est une convention visuelle, pas
  une information accessible.

**Règle de pouce :** si retirer le `::before` / `::after` fait perdre une
information à un utilisateur, cette information doit être déplacée dans
le HTML.
