# Cerințe — React Basics: Bug Tracker

## 1. Scop

Proiect de învățare în care se parcurg, pas cu pas, conceptele obligatorii pentru a înțelege React și a putea construi aplicații web cu React.

Învățarea se face construind **o singură aplicație care crește**: un **Bug Tracker**. Fiecare concept nou adaugă o funcționalitate concretă aplicației.

Domeniul a fost ales intenționat: bug-urile, severitatea, statusul și persoana asignată sunt noțiuni pe care un QA le cunoaște deja, așa că atenția poate rămâne pe React, nu pe logica de business.

## 2. Public țintă

- Ingineri **QA Automation începători în web**.
- Cunosc cel puțin un alt limbaj de programare (de exemplu **Java**), dar **nu au experiență cu JavaScript, TypeScript sau React**.
- Explicațiile pornesc de la ce știu deja și folosesc analogii cu Java și cu instrumentele de testare cunoscute:

| Ce știu deja (Java / QA)       | Echivalent în proiect                         |
| ------------------------------ | --------------------------------------------- |
| `interface` / clasă de date    | `type` / `interface` în TypeScript            |
| Clasă cu câmpuri și metode     | Componentă funcțională cu props și state      |
| Câmpuri private + setter       | `useState` (valoare + funcție de actualizare) |
| Maven / Gradle                 | npm + `package.json`                          |
| JUnit                          | Vitest                                        |
| Selenium WebDriver             | Playwright                                    |
| Page Object Model (Selenium)   | Page Object Model (Playwright)                |

## 3. Mod de lucru

1. Codul **nu se generează din start**. Agentul AI ghidează, iar cursantul scrie codul.
2. Se lucrează **un singur concept pe pas**, în ordinea din curriculum (secțiunea 5).
3. Fiecare pas urmează același ciclu:
   1. **Explicație**: ce este conceptul și ce problemă rezolvă, cu o analogie din Java.
   2. **Exemplu minim**: un fragment scurt de cod, nu funcționalitatea completă.
   3. **Implementare**: cursantul aplică conceptul în Bug Tracker.
   4. **Review**: agentul verifică codul și explică greșelile și capcanele.
   5. **Test**: se scrie cel puțin un test pentru funcționalitatea nouă.
   6. **Commit**: se salvează progresul și se bifează modulul în roadmap.
4. Se trece la pasul următor doar după confirmarea cursantului.
5. Agentul scrie cod complet doar la cererea explicită a cursantului.

Regulile detaliate pentru agenți sunt în [AGENTS.md](../AGENTS.md).

## 4. Stack tehnic

- **Node.js** (versiune LTS) și **npm**
- **Vite** (creare proiect, server de dezvoltare, build)
- **React** cu **TypeScript** (mod `strict`)
- **React Router** (navigare între pagini)
- **Vitest** + **React Testing Library** (teste unitare și de componentă)
- **Playwright** (teste end-to-end)
- **json-server** (API simulat, fără backend real)
- **ESLint** + **Prettier** (calitatea și formatarea codului)

## 5. Curriculum

Fiecare modul conține: conceptul învățat, funcționalitatea adăugată în Bug Tracker și testul așteptat.

| #  | Concept | Funcționalitate în Bug Tracker | Test așteptat |
| -- | ------- | ------------------------------ | ------------- |
| 0  | **Mediu și unelte**: Node, npm, Vite, structura proiectului. **JS/TS esențial pentru Java devs**: `let`/`const`, arrow functions, destructuring, spread, module (`import`/`export`), `map`/`filter`/`find`, Promises și `async`/`await`, tipuri, `interface`, union types | Proiect creat cu Vite, rulează local; tipul `Bug` definit | Primul test Vitest care rulează (de ex. o funcție utilitară) |
| 1  | **Componente și JSX** | Layout static: antet, titlu, listă de bug-uri scrisă manual | Antetul și titlul sunt afișate |
| 2  | **Props**, tiparea props, `children` | Componenta `BugCard` care primește datele unui bug | `BugCard` afișează titlul, severitatea și statusul primite |
| 3  | **Randare condiționată și liste** (`map`, `key`) | Lista de bug-uri generată din date mock; mesaj „Nu există bug-uri” când lista e goală | Numărul de carduri corespunde datelor; mesajul pentru listă goală |
| 4  | **Evenimente și `useState`**, imutabilitate | Schimbarea statusului unui bug (de ex. Deschis → În lucru → Rezolvat) | Click pe buton schimbă statusul afișat |
| 5  | **Formulare controlate** | Formular „Adaugă bug” cu validare (titlu obligatoriu, severitate) | Mesaje de validare; bug-ul nou apare în listă |
| 6  | **Ridicarea stării (lifting state up) și compoziție** | Filtre după severitate și status, partajate între componente | Filtrarea afișează doar bug-urile potrivite |
| 7  | **`useEffect` și preluarea datelor** | Încărcarea bug-urilor dintr-un API simulat (json-server); stări de încărcare și eroare | Mesajul de încărcare, datele afișate, mesajul de eroare (cu API mock-uit) |
| 8  | **`useRef`** | Focus automat pe câmpul de titlu din formular; referințe la elemente DOM | Câmpul de titlu are focus la deschiderea formularului |
| 9  | **Custom hooks** | `useBugs` (logica de date), `useLocalStorage` (păstrarea filtrelor) | Testarea hook-urilor; filtrele rămân după reîncărcare |
| 10 | **Context (`useContext`)** | Utilizatorul curent și/sau tema (luminoasă/întunecată) disponibile global | Componentele afișează valoarea din context |
| 11 | **`useReducer`** | Gestionarea stării bug-urilor prin acțiuni (adaugă, editează, șterge, schimbă status) | Teste pentru reducer (funcție pură) |
| 12 | **Rutare (React Router)** | Pagini: listă, detalii bug `/bugs/:id`, pagină 404 | Navigarea între pagini; 404 pentru rute inexistente |
| 13 | **Performanță**: `useMemo`, `useCallback`, `React.memo` | Optimizarea filtrării și a listei de carduri | Comportamentul rămâne același (testele existente trec) |
| 14 | **Error boundaries, `Suspense`, `lazy`** | Încărcarea leneșă a paginii de detalii; ecran de eroare prietenos | Ecranul de eroare apare când o componentă aruncă excepție |
| 15 | **Testare end-to-end cu Playwright** | Fluxuri principale: adăugare bug, filtrare, schimbare status, navigare | Teste E2E cu Page Object Model |
| 16 | **Build și deploy** | Build de producție și publicarea aplicației | `npm run build` reușește; aplicația publicată funcționează |

## 6. Cerințe nefuncționale

- **Limba interfeței**: toate textele afișate în aplicație sunt în **română**.
- **Comentariile din cod** sunt în **română**. Numele de variabile, funcții, componente și fișiere sunt în **engleză**.
- **Accesibilitate**: elemente HTML semantice, etichete pentru câmpuri și roluri corecte. Astfel testele pot folosi selectori accesibili, apropiați de felul în care utilizatorul vede pagina.
- **Testabilitate**: `data-testid` stabile se folosesc doar acolo unde nu există un selector accesibil potrivit.
- **Calitate**: codul trece de lint și de verificarea TypeScript fără erori.
- **Fiecare modul** se încheie cu cel puțin un test care trece.

## 7. Criterii de acceptare (pentru fiecare modul)

Un modul este considerat terminat („Done”) când:

- [ ] Conceptul a fost explicat și cursantul îl poate descrie cu propriile cuvinte.
- [ ] Funcționalitatea din curriculum este implementată de cursant.
- [ ] Testul așteptat este scris și trece (`npm test` / `npm run test:e2e`).
- [ ] `npm run lint` și `npm run build` rulează fără erori.
- [ ] Modificările sunt salvate într-un commit.
- [ ] Modulul este bifat în roadmap-ul din [README.md](../README.md).

## 8. În afara scopului

- Backend real și bază de date (se folosește json-server).
- Autentificare și autorizare.
- Biblioteci de management al stării (Redux, Zustand etc.). Se folosesc doar mecanismele din React.
- Framework-uri CSS (Tailwind, Bootstrap etc.). Se folosește CSS simplu sau CSS Modules.
- Framework-uri peste React (Next.js, Remix).

## 9. Livrabile de documentație

| Fișier | Limbă | Rol |
| ------ | ----- | --- |
| `docs/requirements.md` | Română | Acest document: cerințele și curriculumul |
| `AGENTS.md` | Engleză | Sursa unică pentru toate convențiile și instrucțiunile pentru agenți AI |
| `CLAUDE.md` | Engleză | Doar referință către `AGENTS.md` |
| `.github/copilot-instructions.md` | Engleză | Doar referință către `AGENTS.md` |
| `README.md` | Engleză | Prezentarea proiectului, pornire rapidă, roadmap |
