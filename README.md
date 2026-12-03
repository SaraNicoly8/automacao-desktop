# Aula prática: um robô que enxerga a tela

Automação de desktop com Python, VS Code e OpenCV.
Prof. Augusto César · IFAL Maceió.

Slides da aula: https://augustomaceio.github.io/slides/teipi/automa-desktop.html

## O que você vai construir

Um robô que acha o editor de texto na tela, clica nele, escreve um relatório e
fotografa a tela, com planos B e uma tecla de emergência (Esc).

## Requisitos

- Python 3.10 ou superior
- VS Code com a extensão Python
- Bloco de Notas (ou outro editor de texto simples)

## Preparação

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python teste.py
```

Use o `opencv-python` (não o `-headless`) e, de preferência, escala de tela em 100%
e um único monitor.

## Roteiro dos scripts

| Arquivo | Cenário |
|---|---|
| `visao.py` | Funções de localização usadas em toda a aula |
| `teste.py` | Confere a instalação e o fator de escala |
| `01_posicao_fixa.py` | 1. A posição fixa quebra |
| `02_indicacao.py` | 1. Solução: posição por indicação (F8) |
| `03_teclado.py` | 2. O texto vai para a janela errada |
| `04_referencia.py` | 3. Recortar a imagem de referência |
| `05_localizar.py` | 3. Localizar com template matching |
| `06_esperar.py` | 4. Esperar com limite de tempo |
| `07_multiescala.py` | 5. O alvo mudou de tamanho |
| `08_alvo_verde.py` | 6. Botão verde de teste |
| `09_localizar_cor.py` | 6. Detecção por cor (HSV) |
| `10_projeto.py` | Projeto final: plano B em cadeia |

## Segurança

O robô controla o computador de verdade. Para parar: **Ctrl+C** no terminal ou **Esc**
nos scripts que usam essa tecla. No macOS, libere Acessibilidade e Gravação de Tela
para o VS Code/terminal. No Linux, o `pynput` funciona em X11 (costuma falhar em Wayland).
