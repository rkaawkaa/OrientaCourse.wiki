**Ce document présente les différents classes et activités du projet.**


L'activité **Main**, celle sur laquelle l'utilisateur arrive lorsqu'il lance l'application est un écran accueillant chaleureusement l'utilisateur et lui demandant son prénom. Le prénom qu'il rentre est enregistré dans l'object user, à l'attribut username. Puis lorsqu'il clique sur le bouton de validation, on va vérifier si l'utilisateur a déjà accepté une autre fois de donner sa géolocalisation. Si c'est le cas, on navigue directement à l'activité du choix des modes, sinon on naviguera à l'activation AskGeolocalisation.  
  
L'activité **AskGeolocalisation** est l'activité indiquant à l'utilisateur pourquoi il doit nous fournir sa géolocalisation pour pouvoir bien utiliser notre application. Elle comporte donc des textes explicatifs et un bouton pour activer sa géolocalisation. Lorsque ce bouton est cliqué, on lui demande d'accepter la géolocalisation et on navigue vers l'activité du choix de mode.  
  
L'activité **ChooseModeActivity** contient 3 "cards" cliquables et informatives associées aux 3 différents modes de jeux. Lorsque notre utilisateur clique sur une des 3 cards, on enregistre son choix dans un object currentCourse, à l'attribut currentMode, puis on navigue vers l'activité suivante: le choix des parcours.  

  
Dans l'activité **ChooseCourseActivity**, l'utilisateur a désormais la possibilité de revenir à l'activité précedente pour changer le mode de jeu avec la flèche "back" présente sur le supportActionBar. L'activité ChooseCourseActivity présente elle aussi des cartes cliquables, chacune étant associé à un parcours mais, contrairement à l'activité ChooseMode, celle-ci implémente un recyclerView qui est lié à notre data class **Courses**. Effectivement, nous voulons pouvoir ajouter facilement d'autres parcours à notre application. Le recyclerview permet de réaliser cela très facilement.  
Lorsque notre utilisateur clique sur une carte, on enregistre son choix dans l'attribut currentCourse de l'objet currentCourse puis on navigue vers l'activité ResumeCourseActivity.  
  
L'activité **ResumeCourseActivity** affiche à l'utilisateur les informations concernant la course à laquelle il va jouer. Cela lui permet de lui rafraichir la mémoire, ou bien de changer en dernière minute son mode ou son parcours s'il le souhaite. Puis il y'a un bouton qui permet de lancer le jeu. Au clic du bouton, nous enregistrons l'heure du départ dans l'objet currentCourse à l'attribut StartTime. Cela nous permettra plus tard de calculer le temps qu'à mis notre utilisateur a finir le parcours. Finalement, nous lançons le jeu !  
  
L'activité **MapActivity** est celle contenant la carte. A son lancement, on récupère de nouveau la position de l'utilisateur en complétant les attributs currentLatitude et currentLongitude de l'objet user, on centre la carte sur la Rochelle et on y place les marqueurs associés au parcours et au mode de jeu choisi. Toutes les 5 secondes, on va regarder la position de l'utilisateur et vérifier si celui-ci se trouve à moins de 20 mètres d'une balise activable. Si c'est le cas, celle-ci passera de la couleur rouge à verte et sera consideré comme validé. Une fois toutes les balises activées et validées, la course est fini. Nous naviguons vers l'activité **FinishedCourse**  
  
L'activité **FinishedCourse** va calculer le temps total qu'à mis notre joueur a faire le parcours et il le lui affichera. Il lui affichera également un texte récapitulatif du parcours et du mode de jeu qu'il a réalisé. Un beau trophée et un message de félicitations lui est écrit. Finalement, on lui propose un bouton qui lui permet de rejouer. Ce bouton réinitialise les variables à zero pour certaines propriétés de nos objets, (currentCourse, currentMode etc.) et lance l'activité **ChooseMode**.

            
Finalement, les **objets user et currentCourse** nous permettent d'accéder facilement à des propriétés que nous avons besoin dans plusieurs activités différentes. La **data class Courses** elle, permet d'implémenter le recyclerView et d'afficher à l'utilisateur les différents parcours.
