# 🐍 Snake

Jogo da cobrinha feito com `turtle`.

## Como jogar
Use as setas **↑ ↓ ← →** para guiar a cobra até a comida (bolinha azul). Cada comida aumenta a cobra e a pontuação. O jogo termina ao bater na parede ou no próprio corpo.

## Executar
```bash
python main.py
```

## Estrutura
- `main.py` — loop principal e colisões
- `snake.py` — classe `Snake` (segmentos, movimento, direção)
- `food.py` — classe `Food` (posição aleatória)
- `scoreboard.py` — classe `Scoreboard` (pontuação e *Game Over*)

## Conceitos praticados
POO, listas de objetos, herança, tratamento de direções opostas.
