# Implementacja wybranego algorytmu klasteryzacji działającego w środowisku rozproszonym
## Cel projektu
Celem projektu jest stworzenie implementacji wybranego algorytmu klasteryzacji z wykorzystaniem Apache Storm - systemu do realizacji obliczeń w środowisku rozproszonym.

W czasie pracy nad projektem zmianie uległ wybrany przez nas algorytm klasteryzacji. Początkowo korzystaliśmy z algorytmu DBSCAN. Okazało się jednak, że nie jest on algorytmem strumieniowym, co miało ułatwić jego implementację w Apache Storm. Opis tego algorytmu znajduje się w podstronie [Opis algorytmu DBSCAN](https://github.com/dextero/sius-storm-clustering/wiki/Opis-algorytmu-DBSCAN)

Ostatecznie w projekcie wykorzystany został algorytm D-Stream.