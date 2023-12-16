# Komputerowe Prawo Jungli
Gra ta jest wariacją znanej gry imprezowej nazywającej się Prawo Jungli. Cała logika gry obsługiwana jest na linux'owym serwerze napisanych w jęzuk C++, a front-end, czyli to co widzi urzytkownik napisane jest w Pythonie i może być obsługiwane przez dowolną maszynę z interpreterem Pythona oraz nezbędnymi bibliotekami.

![image](https://github.com/rafixxx4k/sieci_komputerowe_projekt/assets/61471528/b8f8392a-8943-4029-8c78-c3f9fbfb124e)

## Zasady gry

### Cel gry
Celem gry jest pozbycie się wszyskich kart posiadanych na ręce (pierwsza liczba wyświetalna za nikiem gracza) oraz tych ze stołu (druga liczba - po znaku 
/)
### Przebieg gry
Każdy gracz podczas swojej tury musi odsłonić kartę, kolejność graczy ustalona jest przeciwnie do ruchu wskazówek zegara. Dodatkowo każdy gracz, pomimo tego, że nie jest to jego tura może wziąć totem, wtedy kolejka przeskakuje do niego i znów jest jego ruch.
### Wzięcie totemu
- Gdy gracz weźmie totem a jego karta jest identyczna pod wzglendem kształtu do karty innego gracza, wszyscy gracze mający taką kartę dzielą się kartami ze stołu gracza biorącego totem.
- Gdy gracz weźmie totem ale jego karta nie pasuje do żadnej karty ze stołu, to bierze on wszystkie karty ze stołu.
