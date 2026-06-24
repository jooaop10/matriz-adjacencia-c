# Representação de Grafo por Matriz de Adjacência em C

Este repositório contém uma implementação simples em C de um grafo não direcionado representado por uma **Matriz de Adjacência**. O programa oferece um menu interativo via console para manipular vértices e arestas, além de exibir informações estruturais do grafo.

---

## 📋 Funcionalidades

O programa permite realizar as seguintes operações:

1. **Limpar Grafo:** Zera todas as adjacências na matriz para o número de vértices definido.
2. **Inserir/Remover Aresta:** Permite adicionar ou remover uma aresta entre dois vértices informados pelo usuário.
3. **Mostrar Matriz:** Exibe a matriz de adjacência formatada no terminal.
4. **Mostrar Graus:** Calcula e exibe o grau de cada vértice (quantidade de conexões).
5. **Mostrar Adjacências:** Lista os vértices adjacentes de cada nó.

---

## 🛠️ Estrutura do Código

O arquivo principal é o `matrizadjacencia.c`, que possui as seguintes funções:

*   `void limparGrafo()`: Inicializa todos os elementos da matriz com `0`.
*   `void imprimirMatriz()`: Imprime a matriz bidimensional de forma legível com cabeçalhos de linhas e colunas.
*   `void modificaAresta()`: Lê a origem, o destino e a ação (1 para adicionar, 2 para remover) e atualiza a matriz simetricamente.
*   `void calcularGraus()`: Soma os valores da linha de cada vértice para obter o seu grau.
*   `void listarAdjacencias()`: Percorre a matriz e lista quais vértices possuem arestas conectadas.
*   `void main()`: Ponto de entrada do programa que gerencia o menu e a leitura da quantidade inicial de vértices.

---

## 🚀 Como Compilar e Executar

Para compilar o código, você precisará de um compilador C (como o `gcc`).

### Compilação:
```bash
gcc matrizadjacencia.c -o matrizadjacencia
```

### Execução:
```bash
./matrizadjacencia
```