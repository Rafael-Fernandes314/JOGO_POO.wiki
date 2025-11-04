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
    - Sistema de pontuação, vida e fases.
    - Detecção de colisões.

* **Extras:**  
    - Efeitos sonoros, textos, e música (Para dano, ataque, mudança de fase, etc).

### 2.2 Arquitetura do Código:

```
Scripts/
├── main.py            # Ponto de entrada (inicialização do jogo)
├── fase1.py           # Lógica principal (estado do jogo, loop principal)
├── player.py          # Definição do personagem principal (sprite, movimentação, combate)
├── enemy.py           # Lógica dos inimigos e monstros
├── npc.py             # Personagens não jogáveis (NPCs)
├── menu.py            # Menu inicial do jogo.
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

* Implementação de HUD (vida, fundo, sprites)
* Inimigos simples (movimentação e dano básico)
* Ajustes de colisões
* Tela de menu

### Etapa 3: Design de Fases (Semana 7-9):

* Criação e ajustes de fases (Fases 2 e 3)
* Sistema de combate inicial (Dano e game over)

### Etapa 4: Interações (Semana 10-12):

* Transições entre áreas
* Correções de bugs

### Etapa 5: Combate Avançado (Semana 13-15):

* Sistema de colisão aprimorado
* Criação de inimigos com habilidades diferentes.
* Sprites de inimigos variados.

### Etapa 6: Interface e Acessos (Semana 16-18):

* Aprimoração do combate (Ataque em geral)
* Ajustes de dificuldade

### Etapa 7: Polimento (Semana 19-21):

* Cutscenes
* Comando de voz ("SAIR" para fechar o jogo)
* Fases restantes

### Etapa 8: Testes e Ajustes (Semana 22-24):

* Inclusão de Easter Egg
* Correções finais
* Testes com jogadores (usabilidade, bugs, sugestões)
* Ajustes baseados em testes (mecânicas, balanceamento)

## 4. Requisitos técnicos

### 4.1 Exemplos de dependências (requirements.txt)

```
pygame == 2.6.1
```