#On importe l'interface graphique dans le code

#On importe les sons des instruments : 
   #Piano
   #Orgue
   #Clavecin
   #Batterie)

#On crée une liste pour chaque note
listeNote = [C, Db, D, Eb, E, F, Gb, G, Ab, A, B, C2b, C2, D2b, Db, E, Fb, F, Gb, G]

#on associe à chaque note une touche du clavier
for loop in range (len(listeNote)) :
   listeNote[loop] = input()
   #avoir un panneau qui dise : "la note C équivaut à (rentrer une touche)"
