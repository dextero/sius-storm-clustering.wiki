Celem projektu jest stworzenie implementacji wybranego algorytmu klasteryzacji z wykorzystaniem Apache Storm - systemu do realizacji obliczeń w środowisku rozproszonym.

Wybranym przez nas algorytmem klasteryzacji jest [DBSCAN](http://en.wikipedia.org/wiki/DBSCAN)
Jest to jeden z bardziej popularnych algorytmów, który w porównaniu z algorytmami konkurencyjnymi daje bardzo dobre rezultaty: http://jaquesgrobler.github.io/Online-Scikit-Learn-stat-tut/auto_examples/cluster/plot_cluster_comparison.html
![comparison](http://i.imgur.com/vrNBzJd.png)

Schemat działania algorytmu:
Mamy dostępny zbiór punktów w przestrzeni, które muszą zostać sklasteryzowane. Punkty są przypisywane do określonych kategorii:
* core points - punkty, z których minPts innych punktów znajduje się w odległości ε od tych punktów i wszystkie są one bezpośrednio osiągalne.
* punkty osiągalne - dany punkt q jest osiągalny od punktu p, jeśli istnieje ścieżka od punktu p do q: p_1,...,p_n, gdzie p_1=p i p_n=q, gdzie punkt p_i+1 jest osiągalny od punktu p_i.
* outliers - punkty, które nie są osiągalne z żadnego innego

Ideą jest formowanie klastrów zawierających punkt core i wszystkie punkty, które są z niego osiągalne. W ten sposób bazując na początkowym zbiorze punktów można podzielić je na parę klastrów.
Klaster zawiera przynajmniej jeden punkt core, a punkty nie będące core points są brzegiem tego klastra, gdyż nie można z nich osiągnąć do osiągnięcia dalszych punktów.
