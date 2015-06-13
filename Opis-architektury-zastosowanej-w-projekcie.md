Poniżej znajduje się wygląd oraz opis architektury stworzonej na potrzeby projektu.
![Topology](http://i.imgur.com/UpCbzrn.png)

## Opis elementów diagramu:

Spout - jest odpowiedzialny za inicjalizację działania aplikacji i stworzenia topologii. Jest także źródłem danych, które są przesyłane do dalszych boltów

DF Bolt - DataFilter Bolt - do każdego filtra trafiają wszystkie dane przesłane ze Spouta. Następnie w filtrach dzielone są na odpowiednie obszary według ustalonych przedziałów współrzędnych. 

D-Stream Bolt - trafiają do niego dane przefilitrowane przez DataFilter Bolt. To tutam wykonywany jest algorytm klasteryzacji D-Stream.

Merging Bolt - odpowiedzialny za łączenie wyników ze wszystkich D-Stream Boltów