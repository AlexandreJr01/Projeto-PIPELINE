# 🧠 Projeto Pipeline MIPS

Simulador de um processador **MIPS Pipeline** implementado em **C**, desenvolvido por uma equipe de dois integrantes ao longo de **quatro sprints**.

---

## 😎 Descrição

Este simulador interpreta e executa **instruções binárias no formato MIPS**, utilizando a **arquitetura pipeline**, na qual várias instruções são processadas em diferentes estágios simultaneamente.

Durante a execução, o simulador é capaz de:

- Carregar um arquivo `.mem` contendo as instruções binárias.  
- Salvar:
  - Um arquivo `.asm` com as instruções **decodificadas**.  
  - Um arquivo `.dat` com o **conteúdo da memória de dados**.  
- Realizar **retrocesso (back)** de estados, por meio de uma **pilha de estados**, permitindo retornar a múltiplas etapas anteriores da simulação.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** C  
- **Arquitetura:** MIPS Pipeline  
- **Estruturas de Dados:** Pilha (Stack)  
- **Bibliotecas:** `ncurses`, `math.h`

---

## 🚀 Como Executar

1. Compile o código com o compilador de sua preferência:
   ```bash
   gcc Pipeline_MAIN.c Pipeline_TAD.c -o PIPE -lncurses -lm
2. Execute o programa
   ```bash
   ./PIPE
