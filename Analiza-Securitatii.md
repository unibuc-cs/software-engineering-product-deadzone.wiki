## Completarea Data Box-urilor din formularele de Create Game si Join Game

### Riscuri:
- Utilizatorul introduce date malitioase care pot fi rulate ulterior de cod
- Utilizatorul completeaza campurile cu date ce nu au sens sau nu pot fi interpretate de cod (exemplu: semne precum '?', '!', etc. pentru un camp care asteapta adresa sau portul unei sesiuni de joc)

### Solutii:
- Inlocuirea, unde este posibil, a casutelor de text cu meniuri unde optiunile sunt clare si restranse (Dropdown Menu, implementari similare cu Radio Buttons, butoane in loc de campuri de text, etc.)
- Restrangerea caracterelor ce pot fi tastate de utilizator intr-un camp de input (exemplu: pentru adresa/port a unei sesiuni de joc putem permite doar cifre)
- Daca Data Box-urile contin valori implicite deja tastate, atunci acestea nu trebuie sa contina caractere pe care utilizatorul insusi nu le poate tasta, deoarece ar putea fi folosite de acesta

<br/> <br/>

## Trimiterea pachetelor JSON intre Clienti si Server

### Riscuri:
- Un client trimite catre server pachete ce nu respecta formatul sau care contin date false despre starea clientului respectiv sau a altor clienti conectati
- Un client poate impersona alt client prin datele pe care le trimite
- Un utilizator isi poate modifica/hack-ui clientul astfel incat sa trimita pachete malformate catre server si sa afecteze experienta tuturor celorlalti clienti conectati la sesiunea de joc
- Implementarea curenta instantiaza serverul pe masina utilizatorului care a pornit sesiunea de joc (acest jucator purtandu-se atat ca un client, cat si ca un server). Exista astfel vulnerabilitati daca acel client isi modeaza/hack-uieste propria implementare a serverului pentru a castiga un avantaj in raport cu ceilalti clienti ce se conecteaza

### Solutii:
- Serverul poate ignora pachetele care nu respecta formatul sau care contin date false, eventual excluzand clientul respectiv din sesiune, daca trimiterea lor persista si ingreuneaza serverul
- Determinarea corectitudinii pachetelor poate avea loc la nivel de server, prin verificari aditionale asupra pachetelor primite si prin stocarea in server a unor metadate despre fiecare client in parte (exemplu: serverul poate memora ultima pozitie pe harta pe care o stie pentru fiecare client in parte, astfel nefiind posibil ca un client sa trimita pachete cu date false, unde ar incerca sa isi schimbe pozitia in mod spontan astfel incat sa castige un avantaj in raport cu ceilalti utilizatori)
- Rularea serverului ar putea fi mutata pe o masina neutra, unde se garanteaza ca implementarea nu este alterata pentru a favoriza un anumit client

<br/> <br/>

