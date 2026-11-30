# Appunti NetworkX (Grafi in Python)

## 1. Creazione del grafo e aggiunta di nodi/archi
```python
import networkx as nx

G = nx.Graph()      # Grafo NON orientato
DG = nx.DiGraph()   # Grafo ORIENTATO

# Aggiunta nodi
G.add_node(nodo)
G.add_nodes_from(lista_nodi)

# Aggiunta archi (con o senza peso)
G.add_edge(u, v)
G.add_edge(u, v, weight=10.5)
G.add_weighted_edges_from([(u, v, 10.5), (v, w, 3.0)])
```

## 2. Ispezione di nodi, archi, gradi e pesi
```python
# Numero di nodi e archi
n_nodi = G.number_of_nodes()
n_archi = G.number_of_edges()

# Controlli di esistenza
G.has_node(u)
G.has_edge(u, v)

# Vicini e grado
vicini = list(G.neighbors(u))          # Per Graph (e successori per DiGraph)
predecessori = list(DG.predecessors(u)) # Solo per DiGraph
grado = G.degree(u)                    # Per DiGraph esistono in_degree(u) e out_degree(u)

# Leggere e modificare il peso di un arco
peso = G[u][v]["weight"]
G[u][v]["weight"] += 1

# Iterare sugli archi con dati
for u, v, data in G.edges(data=True):
    print(u, v, data["weight"])
```


    distanza = nx.dijkstra_path_length(G, source=u, target=v, weight="weight")
```
