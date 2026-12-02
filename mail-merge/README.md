# ✉️ Mail Merge

Gera cartas personalizadas: lê uma lista de nomes e substitui o marcador `[name]` do modelo de carta, criando um arquivo para cada convidado.

## Executar
```bash
python main.py
```
As cartas são salvas em `Output/ReadyToSend/` (pasta ignorada pelo Git, pois é gerada pelo script).

## Estrutura
```
mail-merge/
├── main.py
├── Input/
│   ├── Letters/starting_letter.txt   # modelo com o marcador [name]
│   └── Names/invited_names.txt       # um nome por linha
└── Output/ReadyToSend/               # cartas geradas
```

## Conceitos praticados
Leitura e escrita de arquivos, `with open`, `str.replace`, f-strings.
