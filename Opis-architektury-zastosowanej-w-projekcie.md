Poniżej znajduje się wygląd oraz opis architektury stworzonej na potrzeby projektu.
![Topology](http://i.imgur.com/UpCbzrn.png)

Opis elementów diagramu:

Spout - jest odpowiedzialny za inicjalizację działania aplikacji i stworzenia topologii. Jest także źródłem danych, które są rozdzielane do dalszych boltów.

DF Bolt - DataFilter Bolt - trafiają do niego tylko punkty o współrzędnych z określonego przedziału.