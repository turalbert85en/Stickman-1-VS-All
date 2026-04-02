# Stickman-1-VS-All
you are the one who left against the world masters of fighting
import pygame
import random
import asyncio # Необходимо для работы в браузере

# Инициализация
pygame.init()

SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Стикмен: Битва за Выживание")

# Цвета
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (200, 0, 0)
GREEN = (0, 200, 0)
GRAY = (200, 200, 200)

font = pygame.font.Font(None, 36)

class Character:
    def __init__(self, name, health, attack, x, y, color):
        self.name = name
        self.max_health = health
        self.health = health
        self.attack_power = attack
        self.rect = pygame.Rect(x, y, 60, 100)
        self.color = color

    def draw(self, surface):
        # Рисуем "заглушку" вместо картинок для совместимости
        pygame.draw.rect(surface, self.color, self.rect)
        # Полоска здоровья
        bar_width = 60
        health_width = (self.health / self.max_health) * bar_width
        pygame.draw.rect(surface, RED, (self.rect.x, self.rect.y - 20, bar_width, 10))
        pygame.draw.rect(surface, GREEN, (self.rect.x, self.rect.y - 20, health_width, 10))

    def take_damage(self, dmg):
        self.health = max(0, self.health - dmg)

# Функция создания врага в зависимости от сложности
def create_enemy(difficulty_level):
    # Сложность: 1 - Легко, 2 - Нормально, 3 - Сложно, 4 - Безумие
    names = ["Скелет", "Тролль", "Демон", "Бог Смерти"]
    multiplier = difficulty_level * 0.8
    
    name = names[min(difficulty_level-1, 3)]
    hp = int(100 * multiplier)
    atk = int(10 * multiplier)
    
    return Character(name, hp, atk, 600, 300, (50, 50, 50))

async def main():
    player = Character("Стикмен", 150, 20, 100, 300, (0, 0, 255))
    difficulty = 1
    enemy = create_enemy(difficulty)
    
    msg = "Выберите сложность: 1, 2, 3 или 4 на клавиатуре"
    game_state = "MENU" # MENU, BATTLE, GAMEOVER
    
    running = True
    while running:
        screen.fill(WHITE)
        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            
            if event.type == pygame.KEYDOWN:
                if game_state == "MENU":
                    if event.key in [pygame.K_1, pygame.K_2, pygame.K_3, pygame.K_4]:
                        difficulty = int(event.unicode)
                        enemy = create_enemy(difficulty)
                        game_state = "BATTLE"
                        msg = f"Уровень {difficulty}. Нажмите Пробел, чтобы атаковать!"
                
                elif game_state == "BATTLE":
                    if event.key == pygame.K_SPACE:
                        # Ход игрока
                        dmg = player.attack_power + random.randint(-5, 5)
                        enemy.take_damage(dmg)
                        
                        if enemy.health <= 0:
                            msg = "Победа! Нажмите R для рестарта"
                            game_state = "GAMEOVER"
                        else:
                            # Ответ врага
                            e_dmg = enemy.attack_power + random.randint(-3, 3)
                            player.take_damage(e_dmg)
                            if player.health <= 0:
                                msg = "Вы пали... Нажмите R для рестарта"
                                game_state = "GAMEOVER"

                elif game_state == "GAMEOVER":
                    if event.key == pygame.K_r:
                        player.health = player.max_health
                        game_state = "MENU"
                        msg = "Выберите сложность: 1, 2, 3 или 4"

        # Отрисовка
        player.draw(screen)
        enemy.draw(screen)
        
        text_surf = font.render(msg, True, BLACK)
        screen.blit(text_surf, (SCREEN_WIDTH//2 - text_surf.get_width()//2, 50))
        
        info_text = font.render(f"HP: {player.health}  VS  {enemy.name} HP: {enemy.health}", True, BLACK)
        screen.blit(info_text, (SCREEN_WIDTH//2 - info_text.get_width()//2, 500))

        pygame.display.flip()
        await asyncio.sleep(0) # Важно для работы в браузере

# Запуск
if __name__ == "__main__":
    asyncio.run(main())
