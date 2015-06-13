D-Stream - algorytm klasteryzacji wykorzystujący pojęcie gęstości. 

Na początku działania algorytmu tworzona jest lista gridów zwanych density grids. W każdym kroku czasowym d-wymiarowy (w naszym przypadku są to dwa wymiary) zestaw danych, które są przydzielane do odpowiednich gridów. Na podstawie danych, które znajdują się w gridzie w każdym kroku wyliczana jest jego gęstość i akutalizowana, gdy do grida trafią nowe dane.

Jeśli dany grid ma wystarczająco dużą gęstość, trafia do określonego klastra, pozostałe, nieprzydzielone z powodu zbyt małej gęstości grid są oznaczane jako NO_CLASS. Grid może zostać także usunięty z klastra, jeśli po otrzymaniu nowych danych jego gęstość będzie zbyt mała. Gridy będące blisko siebie 

W algorytmie D-Stream można wydzielić dwie ważne części klasteryzacji: **initial clustering** i **adjust clustering**.

Procedura initial clustering wygląda następująco:

Mając daną list gridów, aktualizujemy ich gęstość.

Odpowiednio gęste gridy są przydzielane do klastrów.

Następnie dla każdego klastra c iterujemy po wszystkich gridach zewnętrznych (grid zewnętrzny to taki, który nie ma sąsiadów znajdujących się w każdym wymiarze wokół niego) i jeśli dany grid sąsiadujący znajduje się w innym klastrze c' i rozmiar tego klastra jest większy niż rozmiar klastra c, to wtedy wszystkie gridy z klastra c trafiają do klasta c'. W przeciwnym wypadku to klaster c jest wzbogacany o gridy z c'. 

Jeśli natomiast znaleziony grid nie należy do klastra c', a jest gridem typu transitional (oznacza to, że jest to grid z gęstością zbyt małą, by był klastrem gęstym i wystarczająco dużą, by nie był uznany za grid rzadki), to wtedy taki grid jest dodawany do klastra c.

Wszystkie kroki są wykonywane do czasu aż gridy przestaną zmieniać klastry.

Adjust clustering jest krokiem wykonywanym po initial clustering. Jego procedura wygląda w następujący sposób:

Ponownie aktualizowana jest gęstość we wszystkich gridach.
Następnie iterujemy po wszystkich tych gridach, które w we wcześniejszym wywołaniu algorytmu adjust clustering uległy zmianie na gęste, rzadkie lub transitional.

Jeśli grid jest rzadki, to zostaje usunięty z klastra i oznaczany jako NO_CLASS. 
W takim wypadku może się zdarzyć, że klaster zostanie rozszczepiony na dwa nowe klastry.

Jeśli grid g jest gęsty, to wśród wszystkich sąsiadów tego grida szukamy takiego, który znajduje się w największym klastrze. Jeśli ten znaleziony grid h też gęsty, to:

* Jeśli g jest oznaczony jako NO_CLASS to zostaje oznaczony jako dodany do klastra grida h. 
* Jeśli g znajduje się w klastrze c, a c jest większy od klastra grida h, to elementy klastra, w którym znajduje się grid h, są dodawane do klastra lub odwrotnie.

Jeśli grid h nie jest gęsty, a jest transitional, to:
* Jeśli g jest oznaczony jako NO_CLASS i jeśli dodamy grid g do klastra, w którym znajduje się h i grid g będzie wtedy klastrem zewnętrznym, to wtedy dodajemy grid g do klastra z gridem h.
* Jeśli g znajduje się w klastrze c i rozmiar klastra c jest większy niż rozmiar klastra z gridem h, to przenosimy tego grida h do klasta c

Jeśli g jest gridem transitional to postępujemy jeszcze inaczej, bo przeszukujemy wszystkie sąsiednie klastry gridu g i znajdując największy klaster, który jeśli po przyłączeniu do niego gridu g, ten grid byłby gridem zewnętrznym, to oznaczamy, że grid g nleży do tego klastra.


