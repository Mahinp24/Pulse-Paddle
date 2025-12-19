# Pulse-Paddle
Reflex Arena is a competitive paddle game designed to test player reaction time and control. Each match builds tension as ball speed increases and sound effects reinforce every interaction.
import sys
import random
import math
import pygame

# --- Configuration ---
WIDTH, HEIGHT = 900, 500
FPS = 60
PADDLE_WIDTH, PADDLE_HEIGHT = 12, 100
PADDLE_OFFSET = 20
PLAYER_SPEED = 6
AI_MAX_SPEED = 4.2
BALL_RADIUS = 9
BALL_START_SPEED = 5.0
BALL_SPEED_MULT = 1.05
WIN_SCORE = 10
FONT_NAME = None

# Colors
BG_TOP = (0, 24, 36)
BG_BOTTOM = (0, 16, 26)
PADDLE_COLOR = (207, 230, 255)
BALL_COLOR = (169, 209, 255)
TEXT_COLOR = (230, 238, 246)
MSG_COLOR = (255, 210, 138)


def clamp(v, a, b):
    return max(a, min(b, v))


class Paddle:
    def __init__(self, x, y):
        self.rect = pygame.Rect(int(x), int(y), PADDLE_WIDTH, PADDLE_HEIGHT)

    def move(self, dy):
        self.rect.y = clamp(self.rect.y + dy, 0, HEIGHT - self.rect.height)

    def center(self):
        return self.rect.centery

    def set_center(self, y):
        self.rect.centery = int(
            clamp(y, self.rect.height // 2, HEIGHT - self.rect.height // 2)
        )


class Ball:
    def __init__(self):
        self.r = BALL_RADIUS
        self.reset(random.choice([-1, 1]))

    def rect(self):
        return pygame.Rect(
            int(self.x - self.r),
            int(self.y - self.r),
            self.r * 2,
            self.r * 2,
        )

    def reset(self, direction):
        self.x = WIDTH / 2
        self.y = HEIGHT / 2
        self.speed = BALL_START_SPEED
        angle = random.uniform(-math.pi / 8, math.pi / 8)
        self.vx = direction * self.speed * math.cos(angle)
        self.vy = self.speed * math.sin(angle)


def handle_paddle_hit(ball, paddle):
    ball.speed *= BALL_SPEED_MULT
    offset = (ball.y - paddle.center()) / (paddle.rect.height / 2)
    offset = clamp(offset, -1, 1)

    ball.vy = offset * 5
    ball.vx = -ball.vx / abs(ball.vx) * ball.speed


def draw_net(surface):
    for y in range(10, HEIGHT, 24):
        pygame.draw.rect(surface, (200, 220, 255), (WIDTH // 2 - 1, y, 2, 12))


def main():
    pygame.init()
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption("⭐ Reflex Arena")
    clock = pygame.time.Clock()

    title_font = pygame.font.Font(FONT_NAME, 48)
    font = pygame.font.Font(FONT_NAME, 28)
    small_font = pygame.font.Font(FONT_NAME, 18)

    player = Paddle(PADDLE_OFFSET, HEIGHT / 2 - PADDLE_HEIGHT / 2)
    ai = Paddle(WIDTH - PADDLE_OFFSET - PADDLE_WIDTH, HEIGHT / 2 - PADDLE_HEIGHT / 2)
    ball = Ball()

    player_score = 0
    ai_score = 0
    paused = True
    game_over = False
    show_intro = True

    message = ""
    keys = {"up": False, "down": False}

    SERVE_EVENT = pygame.USEREVENT + 1

    intro_text = [
        "REFLEX ARENA",
        "A competitive paddle game designed to test",
        "player reaction time and control.",
        "",
        "Each rally increases ball speed,",
        "building tension with every hit.",
        "",
        "Mouse or Arrow Keys to Move",
        "SPACE to Start / Pause",
        "R to Restart"
    ]

    running = True
    while running:
        clock.tick(FPS)

        # -------- EVENTS --------
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    running = False

                elif event.key == pygame.K_SPACE:
                    if show_intro:
                        show_intro = False
                        paused = False
                    elif not game_over:
                        paused = not paused

                elif event.key == pygame.K_r:
                    player_score = ai_score = 0
                    paused = True
                    game_over = False
                    show_intro = True
                    ball.reset(random.choice([-1, 1]))

                elif event.key == pygame.K_UP:
                    keys["up"] = True
                elif event.key == pygame.K_DOWN:
                    keys["down"] = True

            elif event.type == pygame.KEYUP:
                if event.key == pygame.K_UP:
                    keys["up"] = False
                elif event.key == pygame.K_DOWN:
                    keys["down"] = False

            elif event.type == pygame.MOUSEMOTION:
                player.set_center(event.pos[1])

            elif event.type == SERVE_EVENT:
                ball.reset(random.choice([-1, 1]))
                paused = False
                pygame.time.set_timer(SERVE_EVENT, 0)

        # -------- UPDATE --------
        if not paused and not game_over:
            if keys["up"]:
                player.move(-PLAYER_SPEED)
            if keys["down"]:
                player.move(PLAYER_SPEED)

            ai_target = ball.y - ai.rect.height / 2
            diff = ai_target - ai.rect.y
            ai.move(clamp(diff, -AI_MAX_SPEED, AI_MAX_SPEED))

            ball.x += ball.vx
            ball.y += ball.vy

            if ball.y <= ball.r or ball.y >= HEIGHT - ball.r:
                ball.vy *= -1

            if ball.rect().colliderect(player.rect) and ball.vx < 0:
                ball.x = player.rect.right + ball.r
                handle_paddle_hit(ball, player)

            if ball.rect().colliderect(ai.rect) and ball.vx > 0:
                ball.x = ai.rect.left - ball.r
                handle_paddle_hit(ball, ai)

            if ball.x < 0:
                ai_score += 1
                paused = True
                pygame.time.set_timer(SERVE_EVENT, 700)

            elif ball.x > WIDTH:
                player_score += 1
                paused = True
                pygame.time.set_timer(SERVE_EVENT, 700)

            if player_score >= WIN_SCORE or ai_score >= WIN_SCORE:
                game_over = True
                paused = True
                message = "Match Over — Press R to Enter the Arena Again"

        # -------- DRAW --------
        for y in range(HEIGHT):
            t = y / HEIGHT
            color = (
                int(BG_TOP[0] * (1 - t) + BG_BOTTOM[0] * t),
                int(BG_TOP[1] * (1 - t) + BG_BOTTOM[1] * t),
                int(BG_TOP[2] * (1 - t) + BG_BOTTOM[2] * t),
            )
            pygame.draw.line(screen, color, (0, y), (WIDTH, y))

        draw_net(screen)
        pygame.draw.rect(screen, PADDLE_COLOR, player.rect, border_radius=6)
        pygame.draw.rect(screen, PADDLE_COLOR, ai.rect, border_radius=6)
        pygame.draw.circle(screen, BALL_COLOR, (int(ball.x), int(ball.y)), ball.r)

        score = font.render(f"{player_score}   {ai_score}", True, TEXT_COLOR)
        screen.blit(score, (WIDTH / 2 - score.get_width() / 2, 10))

        if game_over and message:
            msg = small_font.render(message, True, MSG_COLOR)
            screen.blit(msg, (WIDTH / 2 - msg.get_width() / 2, HEIGHT - 30))

        if show_intro:
            overlay = pygame.Surface((WIDTH, HEIGHT))
            overlay.set_alpha(220)
            overlay.fill((5, 10, 20))
            screen.blit(overlay, (0, 0))

            for i, line in enumerate(intro_text):
                text = title_font.render(line, True, MSG_COLOR) if i == 0 else small_font.render(line, True, TEXT_COLOR)
                y = HEIGHT // 2 - 160 + i * 26
                screen.blit(text, (WIDTH // 2 - text.get_width() // 2, y))

        pygame.display.flip()

    pygame.quit()
    sys.exit()


if __name__ == "__main__":
    main()
