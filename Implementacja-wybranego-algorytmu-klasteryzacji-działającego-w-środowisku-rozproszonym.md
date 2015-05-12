Celem projektu jest stworzenie implementacji wybranego algorytmu klasteryzacji z wykorzystaniem Apache Storm - systemu do realizacji obliczeń w środowisku rozproszonym.

Wybranym przez nas algorytmem klasteryzacji jest [DBSCAN](http://en.wikipedia.org/wiki/DBSCAN)
Jest to jeden z bardziej popularnych algorytmów, który w porównaniu z algorytmami konkurencyjnymi daje bardzo dobre rezultaty: http://jaquesgrobler.github.io/Online-Scikit-Learn-stat-tut/auto_examples/cluster/plot_cluster_comparison.html
![comparison](http://i.imgur.com/vrNBzJd.png)

Schemat działania algorytmu:
Mamy dostępny zbiór punktów w przestrzeni 