## CI/CD

### Scop
Scopul implementării unui pipeline de Continuous Integration (CI) și Continuous Deployment/Delivery (CD) este de a asigura:
- **Build** automat și constant al proiectului (pe fiecare commit sau pull request).
- **Testare** automată (testele unitare și eventual teste funcționale/integrare).
- **Deployment** facil (după ce build-ul și testele au trecut cu succes)

### Tehnologii folosite pentru CI/CD
- **Sistemul de versionare (Git)**: pentru gestionarea codului sursă.  
- **Platforma CI/CD**: GitHub Actions
- **Scripturi de build & test**: Direct din Visual Studio 2022 (msbuild).

---

### Setup  

Pentru a configura proiectul, începem prin clonarea repository-ului folosind comanda:  

```bash
git clone --recursive https://github.com/unibuc-cs/software-engineering-product-deadzone
```

Apoi, navigăm în directorul proiectului:  

```bash
cd software-engineering-product-deadzone
```

Odată ajunși în director, generăm fișierele proiectului rulând:  

```bash
generate_project.bat
```
sau, ne aflăm pe un sistem Unix:  

```bash
./generate_project.bat
```

După generarea proiectului, deschidem și compilăm fișierul soluției:  

```bash
DeadZone.sln
```

### Cerințe adiționale

**Visual Studio** este instalat cu componenta **"Desktop development with C++"** activată.

### Adăugarea de fișiere noi  

Pentru a adăuga fișiere noi în proiect, plasează-le în folderul `DeadZone` și se rulează din nou scriptul de generare a proiectului:  

```bash
generate_project.bat
```

Acest proces va actualiza automat configurația proiectului.

---