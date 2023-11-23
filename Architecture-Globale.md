
`home: true`

L'architecture de notre projet suit la logique suivante :   
  
Nous avons décider d'utiliser des objets **user** et **currentCourse** pour pouvoir transmettre, lire et modifier des données dans plusieurs activités différentes et facilement.  
  
Pour la liste des parcours, nous avons une **data class Courses** que consomme le recyclerView pour afficher les différents parcours.  
  
Autrement, pour chaque écran, nous avons une **classe finissant par Activity**. La navigation d'une activité à une autre est assez simple.  
  
Pour les layouts et les **styles**, nous avons decidé d'en enregistrer certains dans **themes.xml** car ils étaient utilisés à plusieurs endroits de notre application. Cela permet de modifier plus facilement le style et d'avoir un ensemble de style cohérent. 

Pour les **textes que l'on affiche à l'écran**, ils sont enregistrés dans le fichier **string.xml.**
  
  
**Vous pouvez retrouver des informations plus détaillées sur le code dans la documentation "Classes et activités".**