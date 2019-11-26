Struktury/macierze które przyjmują metody rysujące w klasie _DrawGraph_


## Graf zależności pomiędzy plikami:
```python
# Macierz opisuje połączenia pomiędzy plikami
# ["nazwa_modulu(rozmiar_pliku)", waga_krawedzi]
# Waga krawędzi - ilość zależności pomiędzy plikami
x = [['graph_sketcher.py\n(3251)', 'graph_generator.py\n(8566)', 0], 
    ['main.py\n(2905)', 'graph_sketcher.py\n(3251)', 0]]
```
## Graf zależności pomiędzy metodami/funkcjami:
```python
# TODO
```
## Graf zależności pomiędzy modułami:
```python
# Macierzowa reprezentacja grafu - wagi to ilość wystąpienia danej 
# relacji (pomiędzy modułami)
        array = [["",        "main.py", "graphgen.py", "pgraphdraw.py"],
                 ["main.py",       "0",      "1",           "1"],
                 ["graphgen.py",   "0",      "0",           "0"],
                 ["pgraphdraw.py", "0",      "0",           "0"]]


# Zgodnie z kolejnością modułów z macierzy wyżej - wszystkie metody/funckje dla modułu
        array2 = [[],
                  ["count_func", "filter_non_py", "get_imports", "get_graph",
                   "show_info", "get_func_list", "list_func_calls", "get_graph_func"],
                  ["drawGraph"]]
```
## Graf zależności pomiędzy plikami+metodami/funkcjami
```python
# TODO
```
## Graf zależności pomiędzy plikami+modułami:
```python
# TODO
```
## Graf zależności pomiędzy metodami/funkcjami:
```python
# TODO
```
## Graf zależności pomiędzy metodami/funkcjami:
```python
# TODO
```