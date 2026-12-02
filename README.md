# 🐍 Python — Projetos de Estudo

Coleção de projetos em Python desenvolvidos durante meus estudos (curso *100 Days of Code*), cobrindo **programação orientada a objetos**, **manipulação de arquivos**, **pandas** e **interfaces gráficas simples com `turtle`**.

## 📂 Projetos

| Projeto | Descrição | Conceitos |
|---|---|---|
| [🏓 pong-game](pong-game/) | Pong para 2 jogadores | POO, herança, colisões |
| [🐍 snake-game](snake-game/) | Jogo da cobrinha | POO, listas, loop de jogo |
| [🐢 turtle-crossing](turtle-crossing/) | Atravesse a rua sem ser atropelado | POO, níveis de dificuldade |
| [❓ quiz-game](quiz-game/) | Quiz de Verdadeiro/Falso no terminal | POO, modelagem de dados |
| [✉️ mail-merge](mail-merge/) | Gera cartas personalizadas a partir de um modelo | Leitura/escrita de arquivos |
| [🔤 nato-alphabet](nato-alphabet/) | Converte palavras para o alfabeto fonético da OTAN | pandas, dict/list comprehension |
| [🏁 turtle-race](turtle-race/) | Corrida de tartarugas com aposta | `turtle`, `random` |
| [🎨 hirst-painting](hirst-painting/) | Pintura de pontos estilo Damien Hirst | `turtle`, tuplas, `random` |

## ▶️ Como executar

**Requisitos:** Python 3.8+ (com Tkinter, necessário para o `turtle`).

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/python-100-days-projects.git
cd python-100-days-projects

# 2. (Opcional) crie um ambiente virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Instale a dependência (necessária só para o nato-alphabet)
pip install -r requirements.txt

# 4. Entre na pasta do projeto e execute
cd snake-game
python main.py
```

> ⚠️ Execute sempre **de dentro da pasta do projeto** — alguns projetos leem arquivos por caminho relativo.
>
> No Linux, se o `turtle` der erro, instale o Tkinter: `sudo apt install python3-tk`.

## 🙏 Créditos

Projetos baseados no curso [100 Days of Code: The Complete Python Pro Bootcamp](https://www.udemy.com/course/100-days-of-code/), da Dra. Angela Yu.

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
