# Replay para quadras

Um botão na arquibancada marca o lance; o jogador abre o site da quadra e baixa o vídeo do momento.

![Tela do Replay para quadras](tela.png)

## O que faz

- ESP32 para o botão, gravação contínua e corte automático do clipe
- Site do jogador com acesso por código da quadra

**Stack:** C++ (ESP32), Python, ffmpeg, FastAPI, SQLite

**Status:** Em teste. Falta a bancada com placa e webcam reais.

## Como rodar

_O código não está neste repositório; os passos abaixo são os do projeto original._

Requer Python 3.11+ e ffmpeg.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
$env:REPLAY_SEGREDO = "<frase aleatória com 32+ caracteres>"
python -m replay_nuvem.admin criar-quadra --id arena-1 --nome "Arena 1"
uvicorn --factory replay_nuvem.app:criar_app_do_ambiente --port 8000
pytest -v
```

Para gravar, um segundo programa (o agente) lê a câmera e recebe o botão.

## Como eu trabalho

Sou desenvolvedor júnior e programo com Claude Code no dia a dia.

Repositório de apresentação. O código fica em um repositório privado.

Gabriel Richardy · https://gabrielrichardy.com
