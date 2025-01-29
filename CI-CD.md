## CI/CD

### Scop
Scopul implementării unui pipeline de Continuous Integration (CI) și Continuous Deployment/Delivery (CD) este de a asigura:
- **Build** automat și constant al proiectului (pe fiecare commit sau pull request).
- **Testare** automată (testele unitare și eventual teste funcționale/integrare).
- **Deployment** facil (după ce build-ul și testele au trecut cu succes)

### Tehnologii folosite pentru CI/CD
- **Sistemul de versionare (Git)**: pentru gestionarea codului sursă.  
- **Platforma CI/CD**: Poate fi GitHub Actions, Azure DevOps, GitLab CI sau Jenkins. (Alege varianta care se potrivește proiectului tău; în exemplu vom considera GitHub Actions, dar principiile se aplică similar și în alte platforme.)
- **Scripturi de build & test**: Fie direct din Visual Studio 2022 (msbuild / devenv / cmake), fie folosind un fișier `CMakeLists.txt`.