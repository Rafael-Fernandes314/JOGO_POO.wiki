# Documentação do Projeto: Herdeiros do Fim — Python com Pygame

## 1. Visão Geral

**Tecnologia Utilizada**: Python (3.11.9) + Pygame (2.6.1)  
**Descrição**: Jogo de aventura RPG desenvolvido com a biblioteca Pygame, responsável pela renderização gráfica e lógica principal.
**Objetivo**: Criar uma versão funcional e modular do jogo com recursos básicos (movimentação, inimigos, fases) e possibilidade de futuras melhorias.
***

## 2. Descrição Detalhada do Projeto:

**O que é Herdeiros do Fim?**

Herdeiros do Fim é um jogo de aventura em estilo RPG, desenvolvido em 2025 por Rafael Fernandes e Michel Jackson. Nele, o jogador controla personagens em um mundo dividido em fases, enfrentando inimigos e interagindo com NPCs, com o objetivo de encontrar artefatos espalhados pelo cenário. Durante a jornada, o jogador irá explorar mecânicas de combate, progressão e narrativa.

### 2.1 Funcionalidades Principais

* **Motor do Jogo:**  
    - Movimentação (esquerda, direita, pulo).
    - Sistema de combate e dano (Ataque, dano, morte).
    - Comando de voz (Sair do jogo).
    - Aumento de dificuldade por nível.

* **Interface Gráfica:**  
    - Telas de início, game over e seleção de personagem.
    - Sistema de pontuação, poderes e fases.
    - Detecção de colisões.

* **Extras:**  
    - Efeitos sonoros e música (Para dano, ataque, mudança de fase, etc).

### 2.2 Arquitetura do Código:

```
Scripts/
├── main.py            # Ponto de entrada (inicialização do jogo)
├── jogo.py            # Lógica principal (estado do jogo, loop principal)
├── player.py          # Definição do personagem principal (sprite, movimentação, combate)
├── enemy.py           # Lógica dos inimigos e monstros
├── npc.py             # Personagens não jogáveis (NPCs)
├── UI/                # Interface do usuário
│   ├── tela.py        # Renderização gráfica com Pygame
│   └── sounds.py      # Gerenciamento de áudio
└── Utils/             # Utilitários
    ├── config.py      # Constantes (cores, tamanhos, etc)
```
## 3. Etapas de Entrega (Cronograma Detalhado)

### Etapa 1: Protótipo Básico (Semana 1-3):

* Estrutura inicial do projeto (pastas, módulos, arquitetura base)
* Implementação do personagem principal e cenário inicial
* Sistema de movimentação básico
* Primeira fase jogável

### Etapa 2: Lógica do Jogo (Semana 4-6):

* Implementação de HUD (vida, moedas, poderes)
* Inimigos simples (movimentação, dano básico)
* Sistema de combate inicial (ataque, dano, game over)

### Etapa 3: Design de Fases (Semana 7-9):

* Criação e ajustes de fases (layout, obstáculos)
* Transições entre áreas
* Efeitos sonoros e música ambiente
* Primeiros ajustes de colisões

### Etapa 4: Interações (Semana 10-12):

* Implementação de NPCs com sistema de diálogo
* Aprimoramento da IA dos inimigos
* Correções de bugs
* Checkpoints e sistema de salvamento

### Etapa 5: Combate Avançado (Semana 13-15):

* Adição de habilidades e ataques especiais
* Sistema de colisão aprimorado
* Criação de pelo menos um chefão com mecânicas únicas
* Feedback visual no combate (efeitos, partículas)

### Etapa 6: Interface e Acessos (Semana 16-18):

* Tela de menu, opções e créditos
* Implementação de outros personagens jogáveis com mecânicas distintas
* Comando de voz (“SAIR” para fechar o jogo)
* Inclusão de Easter Egg

### Etapa 7: Polimento (Semana 19-21):

* Melhorias na interface e fluidez geral
* Aprimoramento gráfico e de performance (renderização, efeitos)
* Ajustes de dificuldade
* Polimento de transições, diálogos e HUD

### Etapa 8: Testes e Ajustes (Semana 22-24):

* Testes com jogadores (usabilidade, bugs, sugestões)
* Coleta e análise de feedback
* Correções prioritárias
* Ajustes baseados em testes (mecânicas, balanceamento)

### Etapa 9: Finalização (Semana 25-26):

* Correções finais
* Organização completa do projeto (scripts, arte, documentação)
* Geração do arquivo final e entrega

## 4. Requisitos técnicos

### 4.1 Exemplos de dependências (requirements.txt)

```
pygame == 2.6.1
```