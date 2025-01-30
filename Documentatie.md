## Product Vision

&emsp; Proiectul este un joc 2D, un top-down shooter conceput pentru un public larg, in special pentru cei pasionati de sfera gaming-ului.
Aplicatia are 2 moduri de joc: zombie survival si player vs. player. Spre deosebire de alte jocuri, aplicatia noastra are suport pentru multiplayer, permitand conectarea mai multor jucatori la aceeasi runda, ducand la o experienta colaborativa si, respectiv, competitiva. Suport-ul de multiplayer este restrans la un LAN, dar prin intermediul aplicatiei Hamachi, care creeaza un VPN, experienta poate fi extinsa si la participanti din LAN-uri diferite.
Jocul este conceput astfel incat sa fie usor de personalizat de catre oricine. Harta unde au loc rundele, skin-urile jucatorilor, armelor, dar si a zombilor sunt independente de implementarea jocului si pot fi usor modificate.

<br/> <br/>

## Link-uri Demo
### [Demo Metode de Dezvoltare Software](https://www.youtube.com/watch?v=Z8xyivNPW1I)
### [Demo Inginerie Software](https://www.youtube.com/watch?v=mby02kktbOI)

<br/> <br/>

## Requirements
### Developer Requirements

1. Jocul trebuie sa suporte doua moduri: zombie survival si player vs. player.
2. Jocul trebuie sa suporte functionalitatea multiplayer prin LAN si VPN folosind Hamachi.
3. Jocul trebuie sa permita jucatorilor sa isi salveze scorurile si sa acceseze un istoric al scorurilor.
4. Jocul trebuie sa ofere harti generate procedural, skin-uri pentru jucatori, arme și zombi.
5. Jocul trebuie sa includa un tutorial pentru jucatorii noi pentru a invata mecanicile si controalele.
6. Jocul trebuie sa ruleze cat mai rapid si eficient, prin urmare folosim C++ si OpenGL, iar pentru networking avem ENet Library.
7. Pipeline CI/CD pentru livrarea produsului si pentru testarea acestuia.

### User Requirements

1. Jocul ar trebui sa se incarce in maxim 5 secunde.
2. Jocul ar trebui sa suporte cel putin 6 jucatori intr-o singura sesiune multiplayer.
3. Jocul ar trebui sa mentina o rata de cadre de cel putin 30 FPS.
4. Jocul ar trebui sa fie compatibil cu sistemele de operare Windows.
5. Jocul ar trebui sa aiba o interfata prietenoasa si usor de navigat.

<br/> <br/>

## Features

### Multiplayer System:
- **Input:** Suport Multiplayer
- **Activation:** Meniu Joc
- **Action:** Creare instanta locala de server
- **Output:** Sesiune de Multiplayer

### Player Combat System
- **Input:** Jucatorul da comenzi in timpul jocului
- **Activation:** Butoanele apasate de jucator
- **Action:** Activarea actiunilor corespunzatoare in joc
- **Output:** Rularea actiunii declansate

### Shop System
- **Input:** Lista produselor disponibile atunci cand jucatorul intentioneaza sa-si imbunatateasca arsenalul
- **Activation:** Jucatorul intra in interfata magazinului
- **Action:** Afisarea interfetei magazinului, impreuna cu o lista a produselor de vanzare si costurilor lor
- **Output:** Adaugarea in inventar a lucrurilor achizitionate

### Player Customization System
- **Input:** Asset-uri folosite pentru a personaliza aspectul jucatorului
- **Activation:** Utilizarea meniului de personalizare
- **Action:** Afisarea tuturor skin-urilor disponibile
- **Output:** Aplicarea skin-ului ales asupra jucatorului

### Menu System
- **Input:** Jucatorul intentioneaza sa faca tranzitii intre meniuri
- **Activation:** Utilizarea interfetei dedicate
- **Action:** Schimbarea meniului ce este afisat
- **Output:** Aplicarea optiunilor alese de utilizator

<br/> <br/>

## User Stories

1. Ca jucator, vreau sa imi pot salva scorul pe care l-am obtinut si sa am acces la un istoric al scorurilor obtinute de-a lungul timpului pentru a imi putea monitoriza evolutia din timpul jocului.
2. Ca designer de nivel, vreau sa pot personaliza layout-ul nivelurilor intr-o maniera usoara ca sa pot concepe nivele si harti noi intr-un timp scurt.
3. Ca jucator/designer, vreau sa pot personaliza aspectul caracterului pe care il controlez.
4. Ca designer de nivel, vreau sa pot crea usor o modificatie asupra layout-ului, pe care ulterior sa o incarc in joc, astfel incat sa aduc noi schimbari intr-un timp scurt.
5. Ca jucator, vreau sa pot seta dificultatea unei runde, acest lucru afectand performanta inamicilor si scorul final ce poate fi obtinut, astfel incat dificultatea jocului sa fie adaptabila la skill-urile jucatorului.
6. Ca designer, vreau sa pot adauga texturi/animatii noi si sa le pot modifica pe cele existente, astfel incat sa aduc schimbari estetice asupra jocului intr-un timp scurt.
7. Ca jucator, vreau sa primesc feedback sub forma de animatii din partea jocului in urma actiunilor mele, astfel incat sa pot reactiona si intelege rapid evenimentele ce au loc in joc.
8. Ca jucator, vreau sa pot lua decizii ce afecteaza in mod direct desfasurarea jocului, astfel incat evolutia unei runde sa fie dinamica.
9. Ca jucator, vreau sa pot cumpara din shop pickup-uri care sa imi dea abilitati suplimentare in timpul nivelului, astfel incat sa pot personaliza echipamentul pe care il folosesc.
10. Ca jucator, vreau ca progresul din cadrul nivelului sa ramana salvat la inchiderea aplicatiei sau la revenirea in meniul principal, astfel incat sa pot relua jocul odata ce reintru.
11. Ca jucator incepator, vreau sa am acces la un tutorial, astfel incat sa pot invata mecanicile și controalele jocului.
12. Ca jucator, vreau să pot personaliza setările de control, astfel incat sa personalizez experienta jucatorului.
13. Ca jucator, vreau sa existe un sistem de salvare automata si salvare manuala, astfel incat sa pot relua progresul odata ce reintru in runda/joc.
14. Ca jucator, vreau sa primesc feedback auditiv in functie de actiunile pe care le realizez in joc, astfel incat sa pot intelege evolutia rundei si lua decizii rapid in timpul jocului. 
15. Ca jucator, vreau sa am acces la doua moduri de joc: zombie survival si player vs. player, astfel incat sa am un continut variat.
16. Ca jucator, vreau sa pot juca zombie survival atat in singleplayer, cat si in multiplayer, astfel incat sa pot avea o experienta interactiva impreuna cu alti jucatori.
17. Ca jucator, vreau sa existe efecte de post-procesare, astfel incat acestea sa ofere o experienta cat mai imersiva.
18. Ca jucator, vreau sa am o harta generata procedural, astfel incat sa am acces la continut nou de fiecare data, ceea ce va duce la o experienta diferita.

## Diagrams

<br/>

### <u>System Context Diagram</u>
![SystemContextDiagram](https://github.com/user-attachments/assets/5ad641f7-f4cd-48ab-bb48-6ffc86db44bb)

<br/><br/>

### <u>System Container Diagram</u>
![SystemContainerDiagram](https://github.com/user-attachments/assets/246c2e7e-0611-4cc9-acb3-da7cf62aedf3)

<br/><br/>

### <u>Class Diagram</u>
![ClassDiagram](https://github.com/user-attachments/assets/7a136586-232d-494e-a926-932629871648)
