# 🏓 Pong

Clássico Pong para **dois jogadores**, feito com `turtle`.

## Como jogar
| Jogador | Subir | Descer |
|---|---|---|
| Esquerda | `W` | `S` |
| Direita | `↑` | `↓` |

A bola acelera a cada rebatida. Quem deixar a bola passar dá ponto ao adversário.

## Executar
```bash
python main.py
```

## Estrutura
- `main.py` — loop principal e detecção de colisões
- `paddle.py` — classe `Paddle` (raquetes)
- `ball.py` — classe `Ball` (movimento, rebote e velocidade)
- `scoreboard.py` — classe `Scoreboard` (placar)

## Conceitos praticados
Herança de `Turtle`, encapsulamento em classes, detecção de colisão, loop de jogo.
