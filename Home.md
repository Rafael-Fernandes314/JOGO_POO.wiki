# Documentação do Projeto: em Python com Pygame

## 1. Visão Geral

**Tecnologia Utilizada**: Python (3.11.9) + Pygame (2.6.1)  
**Descrição**: Implementação de uma aventura RPG utilizando a biblioteca Pygame para renderização gráfica e lógica de jogo.  
**Objetivo**: Criar uma versão funcional e modular do jogo com recursos básicos (controle do personagem, inimigos, fases) e aberto a futuras melhorias.
***

## 2. Descrição Detalhada do Projeto:

**O que é (nome do jogo)?**

O (nome do jogo) é um jogo de aventura RPG feito em 2025 por Rafael Fernandes e Michel Jackson, onde você controla um personagem num mundo cheio de fases, inimigos, pessoas, e seu objetivo é encontrar artefatos espalhados pelo mundo, enquanto explora as mecânicas do jogo.

### 2.1 Funcionalidades Principais

* **Motor do Jogo:**  
    - Movimentação (esquerda, direita, pulo).
    - Sistema de combate e sistema de dano (Ataque, Dano, Morte)
    - Comando de voz.
    - Aumento de dificuldade por nível.

* **Interface Gráfica:**  
    - Telas de início//game over/seleção de personagem.
    - Sistema de pontuação, poderes e fase.
    - Detecção de colisões.
    - Aumento de dificuldade por nível.

* **Extras:**  
    - Efeitos sonoros e música (Dano, ataque, mudança de fase, etc).

### 2.2 Arquitetura do Código:

```
Scripts/
├── main.py            # Ponto de entrada (inicialização do jogo)
├── jogo.py            # Lógica principal (estado do jogo, loop principal)
├── player.py          # Definição do personagem principal (sprite, movimentação, combate)
├── enemy.py           # Definição e lógica dos inimigos e monstros
├── npc.py             # Definição de personagens não-jogáveis em cenário
├── UI/                # Interface do usuário
│   ├── tela.py        # Renderização gráfica do jogo (Pygame)
│   └── sounds.py      # Gerenciamento de áudio
└── Utils/             # Utilitários
    ├── config.py      # Constantes (cores, tamanhos)
```
## 3. Etapas de Entrega (Cronograma Detalhado)

### Etapa 1: Protótipo Básico (Semana 1-3):

* Organização do projeto (pasta, módulos, arquitetura base).
* Implementação do personagem principal e cenário inicial.
* Sistema de movimentação básico.
* Primeira fase básica jogável.

### Etapa 2: Lógica do Jogo (Semana 4-6):

* Implementação de HUD (vida, moedas, poderes).
* Inimigos simples (patrulha, dano básico).
* Sistema de combate inicial: ataque, dano, game over.

### Etapa 3: Design de Fases (Semana 7-9):

* Criação e melhorias nas fases (layout, obstáculos).
* Transições entre áreas e fases.
* Implementação de efeitos sonoros e música ambiente.
* Primeiros ajustes de colisões.

### Etapa 4: Interações (Semana 10-12):

* Implementação de NPCs com sistema de diálogo.
* Ampliação da IA dos inimigos.
* Correções de bugs nas fases iniciais.
* Introdução de checkpoints e salvamento.

### Etapa 5: Combate Avançado (Semana 13-15):

* Adição de habilidades e ataques especiais.
* Sistema de colisões aprimorado.
* Criação de pelo menos um chefão com mecânicas únicas.
* Feedback visual no combate (efeitos, partículas).

### Etapa 6: Interface e Acessos (Semana 16-18):

* Tela de menu, opções e créditos.
* Implementação de outros personagens jogáveis (com diferenças de mecânica).
* Comando de voz (“SAIR” para fechar o jogo).
* Easter Egg escondido no jogo.

### Etapa 7: Polimento (Semana 19-21):

* Melhorias em interface e fluidez do jogo.
* Aprimoramento gráfico e de performance (renderização, efeitos).
* Ajustes de dificuldade (vida, dano, inimigos).
* Polimento de transições, diálogos e HUD.

### Etapa 8: Testes e Ajustes (Semana 22-24):

* Testes com jogadores (usabilidade, bugs, sugestões).
* Registro do feedback.
* Implementação de correções prioritárias.
* Ajustes com base em testes (mecânicas, balanceamento).

### Etapa 9: Finalização (Semana 25-26):

* Correções finais.
* Organização do projeto (scripts, arte, documentação, etc).
* Geração de arquivo final e entrega.

## 4. Requisitos técnicos

### 4.1 Exemplos de dependências (requirements.txt)

```
pygame == 2.6.1
```