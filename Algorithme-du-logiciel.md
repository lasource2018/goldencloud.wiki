#On importe l'interface graphique dans le code

#On importe les sons des instruments : 
   #Piano
   #Orgue
   #Clavecin
   #Batterie)

#On crée une liste pour chaque note
listeNote = [C, Db, D, Eb, E, F, Gb, G, Ab, A, Bb, B, C2, D2b, D2, E2b, E2, F2, G2b, G2]

#on associe à chaque note une touche du clavier
for loop in range (len(listeNote)) :
   listeNote[loop] = input()
   #avoir un panneau qui dise : "la note C équivaut à (rentrer une touche)"

#fonction importante                                          def appuitouche (touche) = 
                                                                 pygame.KEYDOWN
la fonction qui quand t'appuies sur la touche il faut que =      if keydown K_touche :
le son se lance                                                     son.play(sondelatouche.wav)
le clavier se colore                                                display.draw.rect(taille, largeur, gris)
                                                                 pygame.KEYUP
et lorsque l'on a fini d'appuyer                                 if keyup K_touche :
le son s’arrête                                                     son.stop(sondelatouche.wav)
le clavier se décolore                                              display.draw.rect(taille, largeur, blanc)

