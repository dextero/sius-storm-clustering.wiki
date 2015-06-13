D-Stream - algorytm klasteryzacji wykorzystujący pojęcie gęstości. 

Na początku działania algorytmu tworzona jest lista gridów zwanych density grids. W każdym kroku czasowym d-wymiarowy (w naszym przypadku są to dwa wymiary) zestaw danych, które są przydzielane do odpowiednich gridów. Na podstawie danych, które znajdują się w gridzie w każdym kroku wyliczana jest jego gęstość i akutalizowana, gdy do grida trafią nowe dane.

Jeśli dany grid ma wystarczająco dużą gęstość, trafia do określonego klastra, pozostałe, nieprzydzielone z powodu zbyt małej gęstości grid są oznaczane jako NO_CLASS. Grid może zostać także usunięty z klastra, jeśli po otrzymaniu nowych danych jego gęstość będzie zbyt mała.