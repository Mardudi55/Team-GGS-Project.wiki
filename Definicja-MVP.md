# Wymagania biznesowe MVP — Monitor Danych Blockchain

---

## 1. Cel produktu

Aplikacja będzie łączyć się z publiczną siecią testową Ethereum (Sepolia), monitoruje ją w czasie rzeczywistym, gromadzi dane o blokach i transakcjach, a następnie prezentuje wyniki w konsoli oraz generuje raport końcowy. Uzyte zostaną następujące API do połączenia z siecią:



---

## 2. Wymagania funkcjonalne (Must-Have MVP)

### 2.1 Technologia użyta do budowy aplikacji

- Aplikacja zostanie napisana w Java 25 (LTS).
- Aplikacja nawiązuje połączenie z publiczną siecią testową Sepolia przez bibliotekę Web3j (HTTPS lub WebSocket)
  - [https://www.web3labs.com/web3j-sdk](https://www.web3labs.com/web3j-sdk)
  - [https://docs.web3j.io/latest/quickstart/](https://docs.web3j.io/latest/quickstart/)
- Aplikacja weryfikuje poprawność połączenia przed rozpoczęciem monitorowania.

### 2.2 Pobieranie danych bloków i danych transakcji

| Technologia |                            Wartościowe linki                            |
|:-----------:|:-----------------------------------------------------------------------:|
| Etherscan   | - [https://etherscan.io/apis](https://etherscan.io/apis)<br>- [https://docs.etherscan.io/introduction](https://docs.etherscan.io/introduction) |
| Alchemy     | - link1<br>-link2                                                       |

- System pobiera dane dla co najmniej 100 najnowszych bloków.
- Dla każdego bloku gromadzone są trzy pola: numer bloku, hash bloku, liczba transakcji w bloku.
- Dla 10 najnowszych bloków pobierane są szczegółowe dane transakcji.
- Dla każdej transakcji gromadzone są: hash transakcji, adres nadawcy, adres odbiorcy, wartość (ETH), zużycie gazu (gas used).

### 2.4 Raportowanie konsolowe

- Aplikacja na bieżąco wyświetla w konsoli dane każdego nowo przetworzonego bloku i monitorowanej transakcji.
- Wyświetlane informacje są czytelne i zawierają wszystkie wymagane pola danych.
- Do formatowania danych w konsoli zostanie użyte:
  - [SLF4J]() -fasada loggera
  - [Logback]() - backend loggera
  - [jansi]() - dla kolorowania tekstu


### 2.5 Raport podsumowujący

- Po zakończeniu działania aplikacji (wyłączeniu) generowany jest tekstowy raport podsumowujący.
- Raport zawiera co najmniej: łączną liczbę przetworzonych bloków, łączną liczbę przetworzonych transakcji oraz kluczowe statystyki zagregowane.

---

## 3. Wymagania niefunkcjonalne

### 3.1 Architektura

Aplikacja musi być zbudowana w modelu trójwarstwowym:

| Warstwa | Odpowiedzialność |
|---|---|
| Warstwa Dostępu (Access Layer) | Cała komunikacja z siecią przez Web3j; izolacja kodu sieciowego |
| Warstwa Logiki Biznesowej (Business Logic Layer) | Filtrowanie, agregowanie i analiza surowych danych; obliczanie statystyk |
| Warstwa Raportowania (Reporting Layer) | Wyświetlanie w konsoli; generowanie raportu końcowego |

Żadna warstwa nie może bezpośrednio zależeć od szczegółów implementacyjnych warstwy nieleżącej bezpośrednio poniżej niej.

### 3.2 Jakość kodu

- Kod spełnia zasady SOLID, Clean Code, DRY, KISS i YAGNI.
- Stosowane są spójne konwencje nazewnictwa (camelCase dla zmiennych/metod, PascalCase dla klas).
- Każda klasa i metoda publiczna posiada dokumentację (Javadoc lub komentarz blokowy).

### 3.3 Testy

- Testy jednostkowe pisane są w JUnit 5.
- Pokrycie kodu mierzone jest przy użyciu JaCoCo.
- Minimalne wymagane pokrycie kodu dla Warstwy Logiki Biznesowej: **70–80%**.
- Testy obejmują przypadki brzegowe (puste bloki, brakujące pola, wartości zerowe).

### 3.4 Obsługa błędów

- Aplikacja obsługuje wyjątki sieciowe (utrata połączenia, timeout) bez crashowania.
- W przypadku przekroczenia limitów API (rate limiting) stosowane jest opóźnienie (`Thread.sleep()`).
- Wszelkie błędy krytyczne logowane są do konsoli z czytelnym komunikatem.

### 3.5 Kontrola wersji i współpraca

- Projekt prowadzony jest w repozytorium GitHub z zastosowaniem Git-Flow: gałąź `main` (stabilna), gałęzie `feature/*` dla każdej nowej funkcji.
- Scalanie kodu odbywa się wyłącznie przez Pull Requesty, które musi zatwierdzić co najmniej jeden inny członek zespołu.
- Każdy commit musi mieć opisowy komunikat w języku angielskim.

### 3.6 Ograniczenia czasowe i zespołowe

- Zespół liczy 3–4 osoby.
- Szacowany łączny nakład pracy: 60 godzin.
- Projekt prowadzony metodologią uproszczonego Scruma: Daily Scrum + narzędzia do planowania (np. GitHub Projects, Trello).

---

## 4. Poza zakresem MVP (Out-of-Scope)

Poniższe elementy są świadomie wykluczone z MVP, ale stanowią potencjalne usprawnienia w kolejnych iteracjach: zapis raportów do pliku CSV/JSON, integracja z bazą danych, monitorowanie mempoola, śledzenie cen gazu (Gas Tracker), dashboard graficzny, monitorowanie Smart Contractów przez The Graph.
