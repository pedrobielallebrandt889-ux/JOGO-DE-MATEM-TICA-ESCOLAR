# 🎮 JOGO DE MATEMÁTICA ESCOLAR - Multiplicação & Divisão

Um jogo 2D educativo inspirado em **Mario Kart** para adolescentes aprender multiplicação e divisão de forma divertida!

## 📋 Descrição

Este projeto é um jogo de corrida 2D onde os jogadores precisam responder questões de matemática (multiplicação e divisão) para avançar e vencer as pistas. Combina ação, estratégia e aprendizado matemático.

## 🎯 Features Planejadas

- 🏁 Pistas temáticas diferentes
- ❓ Questões de multiplicação e divisão aleatórias
- 👾 Inimigos (IA) que também competem
- ⚡ Power-ups matemáticos
- 🏆 Sistema de pontuação
- 🎨 Gráficos 2D coloridos
- 🔊 Efeitos sonoros e música

## 🛠️ Tecnologias

- **Python 3.8+**
- **Pygame** - Para renderização 2D

## 📦 Instalação

### 1. Clone o repositório
```bash
git clone https://github.com/pedrobielallebrandt889-ux/JOGO-DE-MATEM-TICA-ESCOLAR.git
cd JOGO-DE-MATEM-TICA-ESCOLAR
```

### 2. Crie um ambiente virtual
```bash
python -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate
```

### 3. Instale as dependências
```bash
pip install -r requirements.txt
```

### 4. Execute o jogo
```bash
python main.py
```

## 📁 Estrutura do Projeto

```
JOGO-DE-MATEM-TICA-ESCOLAR/
├── main.py                 # Arquivo principal do jogo
├── requirements.txt        # Dependências do projeto
├── src/
│   ├── scenes/
│   │   ├── menu_scene.py
│   │   ├── game_scene.py
│   │   └── game_over_scene.py
│   ├── objects/
│   │   ├── player.py
│   │   ├── enemy.py
│   │   └── math_question.py
│   ├── config.py           # Configurações do jogo
│   └── utils.py            # Funções utilitárias
└── assets/
    ├── sprites/
    ├── sounds/
    └── fonts/
```

## 🎮 Como Jogar

1. **Menu Principal** - Selecione o nível de dificuldade
2. **Corrida** - Controle seu personagem na pista
3. **Questões de Matemática** - Responda corretamente para ganhar velocidade
4. **Vença** - Seja o primeiro a cruzar a linha de chegada!

### Controles
- **Setas/WASD** - Mover personagem
- **ESPAÇO** - Selecionar/Confirmar
- **ESC** - Menu

## 👥 Contribuindo

Contribuições são bem-vindas! Sinta-se livre para:
- Reportar bugs
- Sugerir novas features
- Fazer pull requests

## 📝 Licença

Este projeto está sob licença MIT.

## 🚀 Roadmap

- [ ] Estrutura base do jogo com Pygame
- [ ] Sistema de questões matemáticas
- [ ] Mecânicas de corrida (movimento, colisão)
- [ ] Inimigos com IA
- [ ] Multiple pistas
- [ ] Sistema de pontuação
- [ ] Menu e telas de transição
- [ ] Efeitos sonoros e música
- [ ] Refinamento gráfico

---

**Desenvolvido para fins educativos** 🎓
