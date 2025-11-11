# 🚀 Global Solution FIAP 2025 — Otimização de Portfólio de Projetos

## 💡 Tema: O Futuro do Trabalho — Programação Dinâmica

Este projeto aplica quatro abordagens algorítmicas para resolver o problema de otimização de portfólio de projetos, inspirado no clássico Problema da Mochila 0/1. A solução busca maximizar o valor total dos projetos escolhidos sem ultrapassar a capacidade de Horas-Especialista disponíveis.

---

## 👨‍💻 Integrantes

| Nome Completo | RM |
|---------------|----|
| Gustavo Pasquini Lucas | 555454 |
| Augusto Rocha Silva | 556316 |


---

## 🧠 Abordagens Implementadas

1. **Greedy (Gulosa)**  
   Seleciona projetos com maior razão Valor/Horas (V/E).  
   ⚠️ Não garante solução ótima.

2. **Recursiva Pura**  
   Explora todas as combinações possíveis.  
   Complexidade: `O(2^N)`

3. **Top-Down com Memoização**  
   Otimiza a recursiva armazenando subproblemas.  
   Complexidade: `O(N * C)`

4. **Bottom-Up Iterativa**  
   Constrói tabela dinâmica para encontrar a solução ótima.  
   Complexidade: `O(N * C)` ✅ Mais eficiente

---

## 📊 Dados de Exemplo

- **Capacidade máxima:** 10 Horas-Especialista  
- **Projetos disponíveis:**

| Projeto | Valor (V) | Horas (E) |
|--------|-----------|-----------|
| A      | 12        | 4         |
| B      | 10        | 3         |
| C      | 7         | 2         |
| D      | 4         | 3         |

---

## 🧪 Resultados Esperados

| Abordagem         | Valor Máximo | Projetos Selecionados |
|------------------|--------------|------------------------|
| Greedy           | 29 (ou menos) | Depende da ordem       |
| Recursiva Pura   | 29           | A, B, C                |
| Top-Down Memo    | 29           | A, B, C                |
| Bottom-Up        | 29           | A, B, C                |

---

## 🛠️ Requisitos

- Python 3.8+
- Jupyter Notebook (opcional)
- Nenhuma biblioteca externa necessária

---



