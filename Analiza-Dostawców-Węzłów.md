## Infura

### Plusy

1. Brak konieczności utrzymywania własnego węzła
-uruchomienie pełnego node’a wymaga dużej mocy obliczeniowej i pamięci, więc Infura znacząco upraszcza infrastrukturę.
2. Wysoka dostępność i stabilność
-infrastruktura jest utrzymywana przez profesjonalną firmę i ma redundancję serwerów.
3. Szybkie wdrożenie aplikacji Web3
-wystarczy klucz API i można od razu komunikować się z blockchainem.

### Minusy
1. Centralizacja dostępu do blockchaina
-jeśli usługa przestanie działać, aplikacja może stracić dostęp do sieci.
2. Limity zapytań API
-w darmowych lub tańszych planach liczba zapytań jest ograniczona.
3. Mniejsza kontrola nad infrastrukturą
-nie masz pełnej kontroli nad konfiguracją węzła.
________________________________________
## Alchemy

### Plusy
1. Bardzo dobre narzędzia developerskie
-dashboard, monitoring i debugowanie pomagają szybciej wykrywać błędy.
2. Wysoka wydajność API
-zoptymalizowana infrastruktura pozwala obsługiwać dużo zapytań.
3. Zaawansowana analiza danych blockchain
-platforma oferuje dodatkowe funkcje analityczne.
### Minusy
1. Wyższe koszty przy dużym ruchu
-przy większej liczbie użytkowników opłaty mogą rosnąć.
2. Zależność od jednego dostawcy
-podobnie jak w Infura pojawia się problem centralizacji.
3. Niektóre funkcje tylko w płatnych planach
-ogranicza to możliwości w projektach z małym budżetem.
________________________________________
## Etherscan API
### Plusy
1. Bardzo łatwe w użyciu
-API ma prostą dokumentację i szybkie zapytania.
2. Dostęp do wielu danych blockchain
-np. transakcje, kontrakty, saldo adresów.
3. Idealne do analiz i dashboardów
-można szybko budować narzędzia analityczne.
### Minusy
1. Głównie dostęp tylko do odczytu danych
-API nie zastępuje pełnego węzła blockchain.
2. Limity zapytań
-przy większych aplikacjach trzeba przejść na płatny plan.
3. Pełna centralizacja
-wszystkie dane pochodzą z jednego serwisu.
________________________________________
## The Graph
### Plusy
1. Bardzo szybkie zapytania do danych blockchain
-dane są wcześniej zindeksowane, więc wyszukiwanie jest znacznie szybsze.
2. Możliwość tworzenia własnych indeksów danych
-można dostosować strukturę danych do aplikacji.
3. Wspiera architekturę Web3
-działa w bardziej zdecentralizowany sposób niż zwykłe API.
### Minusy
1. Trudniejsza konfiguracja
-trzeba tworzyć i zarządzać subgraphami.
2. Czas indeksowania danych
-zanim dane będą dostępne, muszą zostać przetworzone.
3. Zależność od infrastruktury protokołu
-aplikacja nadal korzysta z zewnętrznej sieci indeksującej.

