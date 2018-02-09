import pygame
from pygame.locals import *

WIDTH = 600
HEIGHT = 480

#couleurs = (rouge, vert, bleu)
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)

#pygame.draw.rect(screen, WHITE, (x, y, longueur, hauteur)

def main():
    pygame.init()
    screen = pygame.display.set_mode((WIDTH, HEIGHT), RESIZABLE)
    mainloop(screen)

def mainloop(screen):
    running = True
    while running == True:
        for event in pygame.event.get() :
            if event.type == QUIT: 
                running == False
        pygame.draw.rect(screen, WHITE, (42, 42, 64, 24))
        pygame.display.update()


    pygame.quit()

main()
