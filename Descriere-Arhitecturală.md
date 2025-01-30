## Sinteza Produsului Arhitectural si Comparatie cu Livrabilul Intermediar

Proiectul final este un joc 2D top-down shooter, axat pe multiplayer si conceput pentru o experienta dinamica si personalizabila. Jocul include doua moduri de joc: Zombie Survival si Team Deathmatch, oferind atat o componenta colaborativa, cat si una competitiva.

Realizari fata de livrabilul intermediar:
- Multiplayer functional – jucatorii se pot conecta si juca impreuna intr-o sesiune multiplayer.
- Doua moduri de joc implementate – atat Team Deathmatch, cat si Zombie Survival, fiind complet functionale.
- Generare procedurala a hartii – fiecare runda poate avea o configuratie diferita a mediului de joc.
- Server implementat – Permite gestionarea conexiunilor si coordonarea jucatorilor intr-o retea LAN sau extinsa prin VPN (Hamachi).
- Personalizare completa a jocului – jocul este modular, elementele de skin-uri, harti sunt usor de modificat de utilizatorii finali fara cunostinte tehnice.
- Suport nativ pentru multiplayer extins – conectarea prin VPN (Hamachi) este posibila, dar nu exista un sistem integrat pentru joc online fara solutii externe, cu exceptia LAN-ului.

Idei propuse in livrabilul intermediar care nu s-au concretizat in dezvoltarea proiectului:
- Post-Processing Effects
- Custom Input
- Weapon Upgrade
- Tutorial

Proiectul a atins majoritatea componentelor propuse in cadrul livrabilului intermediar.


# Descriere Arhitecturala

Aplicatia a avut ca scop dezvoltarea unui joc multiplayer. Astfel am gandit structura ca fiind formata dintr-un Client si un Server.

Server
Serverul este componenta centrala care administreaza toate conexiunile jucatorilor, sincronizeaza starea jocului si gestioneaza evenimentele din joc. Acesta functioneaza pe un protocol modificat folosit in special de biblioteca ENet, care se bazeaza pe o combinatie intre TCP si UDP.

## Diagrame

<br/>

### <u>System Context Diagram</u>
![SystemContextDiagram](https://github.com/user-attachments/assets/5ad641f7-f4cd-48ab-bb48-6ffc86db44bb)

<br/><br/>

### <u>System Container Diagram</u>
![SystemContainerDiagram](https://github.com/user-attachments/assets/246c2e7e-0611-4cc9-acb3-da7cf62aedf3)

<br/><br/>

### <u>Class Diagram</u>
![ClassDiagram](https://github.com/user-attachments/assets/7a136586-232d-494e-a926-932629871648)

