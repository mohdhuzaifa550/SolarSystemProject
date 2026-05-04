# SolarSystemProject
A Solar System project using Python is a fun way to visualize planets orbiting the Sun while learning programming concepts like animation, graphics, and basic physics


import pygame
import math
import random

pygame.init()

WIDTH, HEIGHT = 1000, 800
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Advanced Solar System")

font = pygame.font.SysFont("Arial", 14)

WHITE = (255,255,255)
YELLOW = (255,255,0)

clock = pygame.time.Clock()

# Camera controls
scale = 1
offset_x = 0
offset_y = 0
dragging = False
last_mouse = (0,0)

# Speed control
speed_multiplier = 1

# Stars
stars = [(random.randint(0, WIDTH), random.randint(0, HEIGHT)) for _ in range(200)]

class Moon:
    def __init__(self, distance, radius, speed):
        self.distance = distance
        self.radius = radius
        self.angle = 0
        self.speed = speed

    def draw(self, px, py):
        x = px + self.distance * math.cos(self.angle)
        y = py + self.distance * math.sin(self.angle)

        pygame.draw.circle(screen, (200,200,200), (int(x), int(y)), self.radius)

        self.angle += self.speed * 0.02


class Planet:
    def __init__(self, name, color, radius, distance, speed, info):
        self.name = name
        self.color = color
        self.radius = radius
        self.distance = distance
        self.angle = random.random() * math.pi * 2
        self.speed = speed
        self.info = info
        self.moons = []
        self.screen_pos = (0,0)

    def draw(self, cx, cy):
        global speed_multiplier

        spd = self.speed * speed_multiplier

        x = cx + self.distance * math.cos(self.angle)
        y = cy + self.distance * math.sin(self.angle)

        # Orbit
        pygame.draw.circle(screen, (80,80,80), (int(cx), int(cy)), int(self.distance), 1)

        # Planet
        pygame.draw.circle(screen, self.color, (int(x), int(y)), self.radius)

        # Name
        text = font.render(self.name, True, WHITE)
        screen.blit(text, (x+8, y))

        # Moons
        for m in self.moons:
            m.draw(x, y)

        self.angle += spd * 0.01

        self.screen_pos = (x, y)

    def is_clicked(self, mx, my):
        dx = mx - self.screen_pos[0]
        dy = my - self.screen_pos[1]
        return math.hypot(dx, dy) < self.radius + 5


planets = [
    Planet("Mercury","gray",4,60,4.15,"Closest to Sun"),
    Planet("Venus","orange",6,90,1.62,"Hottest planet"),
    Planet("Earth",(0,191,255),7,120,1,"Our home"),
    Planet("Mars",(188,39,50),6,150,0.53,"Red planet"),
    Planet("Jupiter",(210,180,140),12,200,0.08,"Largest"),
    Planet("Saturn",(222,184,135),10,250,0.03,"Has rings"),
    Planet("Uranus",(175,238,238),8,300,0.01,"Tilted"),
    Planet("Neptune",(65,105,225),8,350,0.006,"Farthest"),
]

# Add Moon to Earth
planets[2].moons.append(Moon(15, 3, 2))

selected_text = "Click a planet"

running = True
while running:
    screen.fill((0,0,0))

    # Draw stars
    for s in stars:
        screen.set_at(s, WHITE)

    # Apply transform manually
    cx = WIDTH//2 + offset_x
    cy = HEIGHT//2 + offset_y

    # Sun
    pygame.draw.circle(screen, YELLOW, (cx, cy), int(20*scale))

    # Draw planets
    for p in planets:
        p.draw(cx, cy)

    # Info text
    info_surface = font.render(selected_text, True, WHITE)
    screen.blit(info_surface, (10,10))

    pygame.display.update()
    clock.tick(60)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        # Zoom
        if event.type == pygame.MOUSEWHEEL:
            scale += event.y * 0.1
            scale = max(0.5, min(2, scale))

        # Drag
        if event.type == pygame.MOUSEBUTTONDOWN:
            if event.button == 1:
                dragging = True
                last_mouse = event.pos

        if event.type == pygame.MOUSEBUTTONUP:
            dragging = False

        if event.type == pygame.MOUSEMOTION and dragging:
            mx, my = event.pos
            dx = mx - last_mouse[0]
            dy = my - last_mouse[1]
            offset_x += dx
            offset_y += dy
            last_mouse = event.pos

        # Click detection
        if event.type == pygame.MOUSEBUTTONDOWN:
            mx, my = event.pos
            for p in planets:
                if p.is_clicked(mx, my):
                    selected_text = f"{p.name}: {p.info}"

        # Speed control (keyboard)
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_UP:
                speed_multiplier += 0.2
            if event.key == pygame.K_DOWN:
                speed_multiplier = max(0, speed_multiplier - 0.2)

pygame.quit()
