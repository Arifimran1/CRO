# Generalized Vertex Cover using Chemical Reaction Optimization

A C++ program that searches for good solutions of the generalized vertex cover problem with Chemical Reaction Optimization (CRO). It belongs to the research behind the paper "Generalized Vertex Cover using Chemical Reaction Optimization", published in Applied Intelligence (Springer).

In the generalized vertex cover problem, every vertex has a cost, and every edge has a cost that depends on how many of its two ends are chosen. The goal is to choose vertices so that the total cost is as small as possible.

## How it works

CRO treats each solution as a molecule and its total cost as potential energy. Four kinds of reaction change the molecules:

| Reaction | Function |
|---|---|
| On-wall collision | `onWall()` |
| Decomposition | `decom()` |
| Collision between molecules | `interMol()` |
| Synthesis | `synthesis()` |

`repairF()` then tries to improve a solution by flipping one vertex.

## Run it

```bash
g++ -O2 -std=c++14 -o cro main.cpp
./cro
```

The program reads its settings from `input.txt`, in this order:

1. Number of datasets
2. File name of each dataset
3. Number of iterations
4. Size of the first population
5. `moleColl`, a number from 0 to 1. Higher means more reactions between two molecules

The search is random, so results differ a little between runs.

## Dataset format

```
<vertices> <edges>
<u> <v> <d0> <d1> <d2>      one line for each edge
<vertex> <cost>             one line for each vertex
```

`d0`, `d1` and `d2` are the cost of an edge when none, one or both of its ends are chosen.

More datasets are in [dataset](https://github.com/Arifimran1/dataset). A second algorithm for the same problem is in [HMA](https://github.com/Arifimran1/HMA).

## Author

Imran Arif, [github.com/Arifimran1](https://github.com/Arifimran1)
