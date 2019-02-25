# Nowa Wersja 

## Odpalanie frontendu lokalnie 
- Musicie ściągnąć sobie npm ([download npm](https://nodejs.org/en/)).
- Trzeba pobrać też front z repozytorium ([repo front](https://github.com/pplutap/JDP-1901-01_front)), możecie to też sobie odpalić w intellij 
- Następnie w terminalu należy wejść do lokalizacji gdzie trzymacie front, wykonać dwie komendy 1) npm install  2) npm start
- W pliku build\src\scripts\endpoints.js należy pozamieniać wszystkie wartości 4000 na 8080.
- Odpalić aplikację backendową i można działać.
- Strona główna sklepu: http://localhost:3000/  
- Możliwość dodawania produktów itp. tutaj: http://localhost:3000/admin-products
- Aby sklep działał poprawnie to trzeba jeszcze dorzucić adnotacje @CrossOrigin("*") w kontrolerach (można to zrobić jednym dopiskiem gdzieś ale jeszcze nie wiem gdzie dokładnie)

- W razie problemów można też zmienić w application.properties wartość spring.jpa.hibernate.ddl-auto na create żeby stworzył sobie od nowa tabele

No i teraz dopracowanie tego żeby działało, może zdążymy w 24h;]