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

### Pași principali în pipeline
1. **Checkout**: se clonează repository-ul.
2. **Setare mediu de build**: instalarea bibliotecilor necesare (freetype, enet, glad, glfw) sau folosirea unui container/VM pregătit cu aceste dependențe.
3. **Compilare**: generarea build-ului (Debug/Release) pe baza setărilor dorite.
4. **Rulare teste**: executarea testelor unitare (din proiectul Unit-Tests) și raportarea rezultatelor.
5. **Generare artefact**: pachetul final (executabilul DeadZone + resursele aferente) se salvează ca artefact (pentru testări ulterioare sau distribuție).
6. **Deploy** (opțional, dacă e configurat CD):  
   - **Staging**: se publică build-ul într-un mediu de test (pe un server de test, folder partajat etc.).  
   - **Production**: dacă totul este validat, se poate publica oficial (release) către utilizatori/jucători.  

---