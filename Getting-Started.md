# Jak otworzyć grę

1. Pobierz repozytorum git
```
git clone https://github.com/rafixxx4k/sieci_komputerowe_projekt.git
```
2. Przejdź do pobranego katalogu
```
cd sieci-komputerowe-projekt
```
3. Skompiluj program serweru i uruchom go
```
g++ game_cpp/*.cpp -o server
./server
```
4. Otwórz terminal dla każdego gracza i wykonaj następujące polecenia
```
cd game_python
python main.py
```