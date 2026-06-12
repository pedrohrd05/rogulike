# Roguelike - Cripta Perdida

## Sobre o projeto

Cripta Perdida é um roguelike desenvolvido em C++ utilizando a biblioteca Raylib.

O jogador explora uma masmorra composta por 9 fases, enfrentando inimigos, coletando itens, evoluindo atributos e derrotando bosses para avançar.

O jogo conta com:

* Sistema de classes (Guerreiro, Mago e Ladino)
* Sistema de níveis e experiência
* Atributos de RPG
* Combate por turnos
* Sistema de dinheiro
* Loja/Sala Segura após bosses
* Armadilhas
* Chaves e portas
* Durabilidade de arma
* Chefes a cada 3 fases
* Fog of War (mapa revelado conforme a exploração)
* Sistema de pontuação

---

## Classes

### Guerreiro

* Vida alta
* Dano médio
* Armadura elevada
* Começa com escudo

### Mago

* Vida baixa
* Alto dano
* Menor resistência

### Ladino

* Vida moderada
* Alta agilidade
* Imune a armadilhas

---

## Controles

| Tecla   | Ação                     |
| ------- | ------------------------ |
| W A S D | Movimentação             |
| SPACE   | Iniciar combate          |
| E       | Interagir / Abrir portas |
| ENTER   | Confirmar opções         |
| ESC     | Voltar/Menu              |

---

## Progressão

* Derrote inimigos para ganhar experiência e dinheiro.
* A cada nível o jogador recebe pontos de atributo.
* A cada 3 fases existe um Boss.
* Após derrotar um Boss, uma Sala Segura é liberada.
* Na Sala Segura é possível:

  * Comprar poções
  * Curar vida
  * Restaurar escudo
  * Restaurar arma
  * Melhorar atributos

---

## Requisitos

* Windows
* Raylib
* GCC/G++ (w64devkit recomendado)

---

## Como compilar

### Caso esteja utilizando a instalação padrão da Raylib

Abra o PowerShell na pasta do projeto:

```powershell
cd C:\Users\SEU_USUARIO\Downloads\T2
```

Configure o compilador da Raylib:

```powershell
$env:Path = "C:\raylib\w64devkit\bin;" + $env:Path
```

Compile:

```powershell
g++ main.cpp -o Roguelike.exe -I"C:\raylib\raylib\src" -L"C:\raylib\raylib\src" -lraylib -lopengl32 -lgdi32 -lwinmm
```

Execute:

```powershell
.\Roguelike.exe
```

---

## Estrutura do projeto

```text
T2/
│
├── main.cpp
├── Roguelike.exe
└── README.md
```

---

## Tecnologias utilizadas

* C++
* Raylib
* Programação Orientada a Objetos
* Estruturas de Dados
* Vetores
* Enumerações
* Sistema de Estados (Telas)
* Colisão e Movimentação em Tempo Real

---

## Autor

Projeto desenvolvido para a disciplina de Programação em C++.

Universidade do Vale do Itajaí (UNIVALI)
Curso de Ciência da Computação
Pedro Henrique Rondon Dittrich, Luiz Miguel Silvino, Vitor Alexandre Andrade Soares, Gabriel Debiasi Meurer
