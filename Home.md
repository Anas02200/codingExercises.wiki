# Exercice : Panier d'achats en ligne
Imaginez que vous développez une application de panier d'achats en ligne en Java. Vous avez pour tâche de créer une classe appelée CartItem pour représenter les articles que les utilisateurs peuvent ajouter à leur panier d'achats. La classe CartItem devrait avoir les attributs suivants :
nomDuProduit (String) - le nom du produit.
quantite (int) - la quantité du produit.
prix (double) - le prix du produit par unité.
De plus, créez une classe PanierAchats qui peut contenir plusieurs objets CartItem. La classe PanierAchats devrait avoir les méthodes suivantes :
ajouterArticle(CartItem article) - Ajoute un CartItem au panier d'achats.
retirerArticle(String nomDuProduit) - Retire un CartItem du panier d'achats en fonction du nom du produit.
calculerPrixTotal() - Calcule et renvoie le prix total de tous les articles dans le panier d'achats.
Maintenant, écrivez un programme Java qui montre l'utilisation de ces classes. Vous devriez créer quelques objets CartItem, les ajouter à un PanierAchats, en retirer certains, et calculer le prix total des articles dans le panier.

