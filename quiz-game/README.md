# ❓ Quiz de Verdadeiro ou Falso

Quiz no terminal com perguntas de Verdadeiro/Falso sobre computação.

## Executar
```bash
python main.py
```
Responda `True` ou `False` (não diferencia maiúsculas de minúsculas). Ao final, é exibida sua pontuação.

## Estrutura
- `main.py` — monta o banco de perguntas e roda o quiz
- `question_model.py` — classe `Question`
- `quiz_brain.py` — classe `QuizBrain` (controle de perguntas, correção e pontuação)
- `data.py` — banco de perguntas

## Conceitos praticados
POO, separação de responsabilidades, transformação de dados (dicionários → objetos).

## Fonte dos dados
As perguntas seguem o formato da [Open Trivia Database](https://opentdb.com/), licenciada sob [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
