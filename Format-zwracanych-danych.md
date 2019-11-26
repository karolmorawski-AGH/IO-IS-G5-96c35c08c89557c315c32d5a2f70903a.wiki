Struktury/macierze które przyjmują metody rysujące w klasie _DrawGraph_


## Graf zależności pomiędzy plikami:
```python
# TODO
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