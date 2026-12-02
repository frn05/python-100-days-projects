# 🔤 Alfabeto Fonético da OTAN

Digite uma palavra e receba a lista com o código fonético de cada letra (ex.: `A` → `Alfa`).

## Executar
```bash
pip install pandas
python main.py
```

Exemplo:
```
Enter a word: Sol
['Sierra', 'Oscar', 'Lima']
```

## Estrutura
- `main.py` — lógica do programa
- `nato_phonetic_alphabet.csv` — tabela letra → código

## Conceitos praticados
`pandas.read_csv`, `iterrows()`, *dictionary comprehension* e *list comprehension*.
