---
title: "Exam Portfolio"
---

# Training App

Et portfolio-projekt hvor vi udvikler en træningsapp gennem semesteret.

Denne side samler udviklingen af vores Training App gennem semesteret og viser, hvordan projektet løbende er blevet udvidet med de teknologier og emner, vi har arbejdet med på studiet.

---

## Project Links

**Code Repository:**  
[github.com/KhattabE/TrainingAppExam](https://github.com/KhattabE/TrainingAppExam)

**Deployed API:**  
[trainingappexam.dk](https://trainingappexam.dk)

**Exam Video:**  
Coming soon

---

## Project Development

| Week | Main Focus |
|---|---|
| Week 1 | JPA Basics |
| Week 2 | JPA Relations |
| Week 3 | Data Integration |
| Week 4 | Concurrency |
| Week 5 | REST API Intro |
| Week 6 | REST & Test |
| Week 7 | Security |
| Week 8 | Deployment & DevOps |

---

## Week 1 – Project Setup, JPA & CRUD

I uge 1 startede vi udviklingen af vores **Training App**. Formålet med appen er at hjælpe brugere med at få et træningsprogram baseret på deres oplysninger, træningsniveau, mål og hvor mange dage om ugen de kan træne.

Fokus i denne uge var at få projektets grundlæggende backend og databaseforbindelse på plads.

### Det har vi arbejdet med

- Oprettet projektets første JPA entity: `User`
- Tilføjet brugeroplysninger som navn, email, alder, højde, vægt og antal træningsdage
- Oprettet enums til:
  - `ExperienceLevel` – Beginner, Intermediate og Advanced
  - `TrainingGoal` – Muscle Gain, Strength, Weight Loss og General Fitness
- Konfigureret JPA og Hibernate
- Forbundet projektet til en fælles PostgreSQL-database
- Oprettet `UserDAO` og `UserDAOImpl`
- Implementeret CRUD-operationer for brugere:
  - Create
  - Read
  - Update
  - Delete

### Resultat

Ved slutningen af uge 1 har vi fået den grundlæggende database- og JPA-struktur på plads. `User`-data kan nu håndteres gennem DAO-laget, og projektet er klar til at blive udvidet med nye entities, relationer og funktioner i de kommende uger.

---

## Week 2 – JPA Relations, JPQL & DAO Tests

I uge 2 byggede vi videre på backend-strukturen i vores **Training App** med fokus på JPA relations, JPQL queries og tests af vores DAO-lag.

### Det har vi arbejdet med

- Oprettet nye entities:
  - `WorkoutProgram`
  - `Exercise`
- Oprettet `MuscleGroup` enum til kategorisering af øvelser
- Tilføjet JPA relations:
  - `User` → `WorkoutProgram` med `@ManyToOne`
  - `WorkoutProgram` → `Exercise` med `@ManyToMany`
- Holdt relationerne simple og uden unødvendige cascade types
- Oprettet DAO interfaces og implementations til:
  - `WorkoutProgram`
  - `Exercise`
- Udvidet `UserDAO` med nye query-metoder
- Implementeret JPQL queries til blandt andet:
  - Træningsprogrammer efter antal træningsdage
  - Øvelser efter muskelgruppe
  - Brugere efter experience level
  - Brugere efter deres tilknyttede workout program
- Opsat JUnit tests til DAO-laget
- Testet CRUD, JPQL queries og relationen mellem `User` og `WorkoutProgram`

### Resultat

Ved slutningen af uge 2 har projektet fået en mere sammenhængende databasestruktur, hvor brugere kan forbindes til træningsprogrammer, og træningsprogrammer kan indeholde flere øvelser.

Vi har samtidig implementeret JPQL queries til at hente data på forskellige måder og verificeret DAO-funktionaliteten med automatiserede tests.

---

## Week 3 – Data Integration & Gemini API

I uge 3 arbejdede vi med **data integration** og integrerede Gemini API i vores **Training App**. Her begyndte vi på en simpel **AI Coach**, som kan sende spørgsmål til Gemini og modtage svar tilbage.

### Det har vi arbejdet med

- Oprettet en `AiCoachService` til kommunikationen med Gemini API
- Brugt Java `HttpClient` til at sende requests til API'et
- Oprettet DTO'er til request-data
- Brugt Jackson til at konvertere Java-objekter til JSON
- Sendt spørgsmål til Gemini gennem en HTTP `POST` request
- Modtaget JSON-respons fra API'et
- Brugt Jackson til at parse svaret
- Hentet selve AI-svaret ud af JSON-strukturen
- Gemte API-nøglen som en environment variable i stedet for at hardcode den
- Oprettet en test, der bekræfter, at integrationen virker og returnerer et gyldigt svar

### Resultat

Ved slutningen af uge 3 har projektet fået en fungerende integration til Gemini API. Training App kan nu sende et spørgsmål til vores AI-service, modtage et svar fra Gemini og returnere selve teksten fra svaret.

Integrationen er testet og fungerer som fundament for, at AI Coach-funktionen kan udvides senere i projektet.

---

## Week 4 – Concurrency & AI Coach Improvements

I uge 4 arbejdede vi med **concurrency i Java** og byggede samtidig videre på vores **AI Coach**. Fokus var både på at forstå, hvordan Java kan håndtere flere opgaver samtidig, og på at gøre svarene fra Gemini mere relevante og brugbare i vores Training App.

### Det har vi arbejdet med

- Gennemgået hvordan `Thread`, `Runnable` og `Callable` bruges til at arbejde med samtidige opgaver
- Arbejdet med `ExecutorService` til at håndtere tasks og `Future` til at hente resultater
- Gennemgået race conditions og de problemer, der kan opstå, når flere threads arbejder med fælles data
- Overvejet hvor concurrency kunne give mening i vores Training App
- Forbedret prompten til Gemini, så den svarer som en simpel og venlig AI fitness coach
- Begrænset AI-svar til 2-4 korte sætninger og maksimalt 80 ord
- Bedt AI Coach om at undgå unødvendige titler og introduktioner
- Tilføjet instruktion om at anbefale professionel sundhedsfaglig hjælp ved spørgsmål
- Oprettet DTO'er til at håndtere candidates, content og parts i Gemini-responsen
- Opdateret testen af `AiCoachService`, så den passer til den forbedrede AI Coach

### Resultat

Vi valgte ikke at implementere concurrency direkte i Training App i denne uge, da de nuværende funktioner ikke havde et naturligt behov for det. I stedet fokuserede vi på at forstå konceptet og overveje, hvor det kan blive relevant senere.

Samtidig blev AI Coach forbedret, så svarene fra Gemini nu er kortere, mere fokuserede og bedre tilpasset appens formål. Strukturen til at håndtere Gemini-responsen blev også gjort mere tydelig ved hjælp af DTO'er.

---

## Week 5 – REST API, Javalin & Documentation

I uge 5 arbejdede vi med at gøre funktionerne i vores **Training App** tilgængelige gennem et REST API. Vi brugte **Javalin** til at oprette endpoints og koblede dem sammen med vores eksisterende DAO-lag, entities og AI Coach.

### Det har vi arbejdet med

- Tilføjet Javalin og oprettet `Application` som startpunkt for REST API'et
- Oprettet controllers og routes til:
  - Users
  - Exercises
  - Workout Programs
  - AI Coach
- Implementeret `GET`, `POST`, `PUT` og `DELETE` endpoints til øvelser
- Tilføjet endpoints til at oprette og hente brugere
- Oprettet et endpoint hvor brugeren kan sende spørgsmål til vores AI Coach
- Tilføjet funktionalitet til at generere et træningsprogram ud fra brugerens oplysninger
- Brugt request- og response-DTO'er, så API'et ikke eksponerer vores entities direkte
- Tilføjet validering af blandt andet navne, IDs, antal sæt og træningsdage
- Arbejdet med HTTP statuskoder som `200`, `201`, `204`, `400`, `404` og `405`
- Tilføjet logging af requests
- Samlet fejlbeskeder i et fælles JSON-format med `status` og `msg`
- Oprettet en `requests.http` fil til manuel test af endpoints i IntelliJ
- Dokumenteret endpoints, JSON-formater og statuskoder i projektets README

### Resultat

Ved slutningen af uge 5 har Training App fået et fungerende **REST API**, som forbinder HTTP requests med projektets eksisterende backend.

Routes og controllers er opdelt efter ansvar, mens DTO'er styrer hvilke data API'et modtager og returnerer. Vi har samtidig tilføjet validering, logging og ensartet fejlhåndtering.

API'et er nu dokumenteret og klar til, at vi kan bygge videre med automatiserede endpoint-tests i næste del af projektet.

---

## Week 6 – REST Assured, Testcontainers & Integration Tests

I uge 6 arbejdede vi med automatiserede tests af vores **Training App**. Vi byggede videre på vores eksisterende DAO-tests og tilføjede tests af REST API'et med **REST Assured** og **Hamcrest**.

Fokus i denne uge var at teste applikationen med kendte data i en separat testdatabase og sikre, at både gyldige requests og almindelige fejlscenarier bliver håndteret korrekt.

### Det har vi arbejdet med

- Tilføjet REST Assured til endpoint-tests
- Brugt Hamcrest til at kontrollere statuskoder og JSON-responses
- Oprettet en separat `HibernateTestConfig` med PostgreSQL og Testcontainers
- Ladet DAO implementations modtage en `EntityManagerFactory`, så de kan bruge testdatabasen
- Oprettet kendte brugere, øvelser og træningsprogrammer før tests
- Testet CRUD-funktionalitet, JPQL queries og relationer i DAO-laget
- Tilpasset `Application`, så Javalin kan startes og stoppes under endpoint-tests
- Testet REST endpoints med både gyldige og ugyldige requests
- Testet cases hvor data ikke findes
- Brugt en testversion af AI Coach under endpoint-tests
- Testet `AiCoachService` med lokale JSON-responses fra en Javalin-server, der efterligner Gemini
- Tilføjet `WorkoutProgramService`, som validerer AI-data og gemmer øvelser, træningsprogram og brugerrelation i én transaktion
- Testet rollback, så en fejl under gemning ikke overskriver brugerens eksisterende træningsprogram
- Opdateret API-dokumentationen i README med nye fejlbeskeder og statuskoder

### Resultat

Ved slutningen af uge 6 har Training App fået en mere komplet testopsætning, som dækker DAO-laget, REST API'et og håndteringen af AI-responses.

Database-tests kører mod en separat testdatabase med kendte data, og AI-tests bruger lokale mock-responses, så testkørslen ikke er afhængig af Gemini API'et.

Den samlede testkørsel gennemførte **36 tests uden fejl**, hvilket giver os større sikkerhed for, at både database-, API- og service-laget fungerer som forventet.

---

## Week 7 – Security, BCrypt & JWT

I uge 7 arbejdede vi med **security** i vores Training App. Fokus var på at beskytte brugerdata og håndtere passwords sikkert med BCrypt samt arbejde videre mod authentication med JSON Web Tokens.

### Det har vi arbejdet med

- Tilføjet et password-felt til vores `User` entity
- Sørget for, at password ikke bliver inkluderet i `toString()`
- Tilføjet BCrypt til projektet til password-hashing
- Oprettet en `PasswordService` til:
  - Hashing af passwords
  - Verificering af passwords
- Tilføjet `getByEmail()` til `UserDAO`
- Oprettet en `AuthService`
- Implementeret registreringslogik
- Kontrolleret om en email allerede eksisterer før registrering
- Hashet brugerens password før det gemmes i databasen
- Implementeret login-logik
- Fundet brugeren ud fra email ved login
- Verificeret det indtastede password mod det gemte BCrypt-hash
- Brugt samme fejlbesked ved forkert email og password, så login ikke afslører hvilke emails der findes
- Arbejdet med JWT og hvordan tokens kan bruges til authentication og beskyttelse af API-endpoints

### Resultat

Ved slutningen af uge 7 har Training App fået fundamentet til et security-lag.

Passwords bliver ikke længere gemt som plain text, men bliver hashed med BCrypt før de gemmes. Vi har samtidig implementeret registrering og login, hvor brugerens password verificeres sikkert mod det gemte hash.

Arbejdet med JWT danner næste del af authentication-laget, så beskyttede endpoints kan kræve et gyldigt token.

---

## Week 8 – Deployment, Docker & CI/CD

I uge 8 arbejdede vi med **deployment og DevOps** og fik vores Training App gjort tilgængelig online. Fokus var på at containerize vores backend med Docker, opsætte en CI/CD pipeline og deploye applikationen til en DigitalOcean server.

### Det har vi arbejdet med

- Oprettet Docker-setup til vores Javalin backend
- Deployet vores REST API på en Ubuntu Droplet hos DigitalOcean
- Opsat PostgreSQL på serveren til applikationens database
- Konfigureret de nødvendige environment variables til production
- Opsat CI/CD med GitHub Actions
- Automatiseret build og deployment af nye versioner af backend
- Arbejdet med Docker images og containers til at køre applikationen
- Tilknyttet vores eget domæne til serveren
- Opsat HTTPS/SSL, så API'et kan tilgås sikkert
- Testet at den deployede API kan tilgås udefra

### Deployment

Training App API'et er nu tilgængeligt på:

**[https://trainingappexam.dk](https://trainingappexam.dk)**

### Resultat

Ved slutningen af uge 8 er vores Training App ikke længere kun et lokalt projekt. Backend, database og Docker-miljø kører nu på DigitalOcean, og API'et kan tilgås gennem vores eget domæne med HTTPS.

CI/CD-pipelinen gør samtidig, at nye ændringer i projektet kan bygges og deployes mere automatisk, hvilket gør det lettere at fortsætte udviklingen frem mod eksamen.

-------------------------------------------------

## Frontend Week 1 – Planning & Figma

I uge 1 begyndte vi at planlægge frontenden til vores **Training App**. Fokus var på at få en idé om, hvordan applikationen skulle se ud, hvilke sider og components vi kunne få brug for, og hvordan brugeren senere skulle kunne interagere med appen.

### Det har vi arbejdet med

- Lavet et design af hjemmesiden i Figma
- Skitseret hvordan Training App skulle se ud visuelt
- Diskuteret forskellige idéer til layout og funktionalitet
- Planlagt blandt andet login, oprettelse af bruger og profil
- Overvejet hvordan brugergrænsefladen senere kan opdeles i mindre React components
- Snakket om hvilke brugerinteraktioner appen senere skal understøtte
- Brugt *Thinking in React* som inspiration til at tænke i components og struktur

### Resultat

Ved slutningen af uge 1 havde vi fået lavet et første visuelt design i Figma og dannet os et overblik over, hvordan frontenden til Training App skulle bygges op.

Vi havde samtidig diskuteret de vigtigste idéer og funktioner, så vi havde et bedre grundlag for at begynde implementeringen i React i den følgende uge.

---

## Frontend Week 2 – React, Components & API Integration

I uge 2 begyndte vi at implementere frontenden til vores **Training App** i React. Vi tog udgangspunkt i designet fra Figma og begyndte at opdele brugergrænsefladen i mindre components.

Fokus var både på at bygge den visuelle struktur, gøre components interaktive og koble React-frontenden sammen med vores eksisterende backend.

### Det har vi arbejdet med

- Oprettet en ny React-applikation med Vite
- Oprettet en `components`-mappe og opdelt frontenden i flere components
- Oprettet blandt andet:
  - `Navbar`
  - `Login`
  - `Register`
  - `Profile`
  - `EditProfile`
  - `WorkoutProgram`
  - `AiCoach`
- Genbrugt designet fra vores tidligere HTML/CSS mockup
- Brugt props til at sende data mellem components
- Brugt `useState` til at håndtere state og formularfelter
- Brugt `useEffect` til at hente brugerdata
- Tilføjet event handlers til blandt andet login, registrering, profilredigering og logout
- Brugt conditional rendering til at vise forskellige dele af applikationen afhængigt af brugerens state
- Koblet React-frontenden sammen med vores deployede REST API
- Implementeret registrering og login gennem `/auth/register` og `/auth/login`
- Gemmer JWT-token i `localStorage` efter authentication
- Henter den aktuelle bruger gennem `/api/users/me`
- Implementeret mulighed for at opdatere brugerens profil gennem en `PUT` request
- Tilføjet frontend til generering og visning af workout programs
- Tilføjet en AI Coach component, som kommunikerer med vores Gemini-baserede backend
- Tilføjet React-frontenden til samme GitHub repository som backend-projektet

### Resultat

Ved slutningen af uge 2 har Training App fået en fungerende React-frontend, som er koblet direkte sammen med vores eksisterende backend.

Brugeren kan nu oprette en konto, logge ind, få vist sine oplysninger, redigere sin profil og logge ud. Frontenden er samtidig forberedt til at vise workout programs og kommunikere med AI Coach.

Vi har dermed bevæget os fra et statisk design til en interaktiv fullstack-applikation, hvor React kommunikerer med vores Java REST API gennem HTTP requests.

---

## Frontend Week 3 – Routing & Security

I uge 3 arbejdede vi videre med vores **Training App** og tilføjede routing og sikkerhed til React-frontenden.

Fokus var på at gøre applikationen til en Single Page Application, hvor brugeren kan navigere mellem forskellige dele af applikationen uden at genindlæse hele siden.

### Det har vi arbejdet med

- Installeret og implementeret React Router
- Brugt `BrowserRouter`, `Routes` og `Route`
- Oprettet routes til blandt andet:
  - Login
  - Register
  - Profile
  - Edit Profile
  - Workout Program
  - Exercise
  - AI Coach
- Implementeret nested routing under `/profile`
- Brugt `Navigate` til redirects
- Brugt `useNavigate()` til navigation efter login og logout
- Brugt `useLocation()` til at holde styr på brugerens nuværende route
- Oprettet en `ProtectedRoute` component
- Beskyttet profile routes, så brugeren skal være logget ind
- Gemmer JWT-token i `localStorage`
- Sender JWT-token med requests til beskyttede backend endpoints
- Håndterer ugyldige eller udløbne login-sessions ved at fjerne tokenet og sende brugeren tilbage til login
- Oprettet en fælles `apiRequest` funktion til requests til backend
- Tilføjet en `NotFound` component til routes, som ikke eksisterer

### Resultat

Ved slutningen af uge 3 fungerer Training App som en Single Page Application med React Router.

Brugeren kan navigere mellem forskellige routes uden at genindlæse hele hjemmesiden, og profile-siderne er beskyttet gennem vores `ProtectedRoute`.

JWT-tokenet gemmes i `localStorage` og bruges, når frontenden sender requests til beskyttede endpoints i vores backend.

---

## Frontend Week 4 – CSS Modules, Theme & Deployment

I uge 4 arbejdede vi videre med styling og struktur i vores **Training App** og gjorde React-frontenden klar til deployment.

### Det har vi arbejdet med

- Omdannet vores styling til CSS Modules
- Oprettet separate `.module.css` filer til vores React components
- Brugt CSS Modules til component-specifik styling
- Brugt Flexbox til blandt andet layout i vores Navbar
- Tilføjet responsive styling med media queries
- Implementeret dark og light theme
- Oprettet `ThemeProvider` og React Context til håndtering af theme
- Gemmer brugerens valgte theme i `localStorage`
- Tilføjet en `ErrorBanner` component til visning af fejl
- Tilføjet en `ErrorBoundary` til håndtering af React-fejl
- Tilføjet styling til blandt andet:
  - Navbar
  - Login
  - Register
  - Profile
  - Edit Profile
  - Workout Program
  - Exercise
  - AI Coach
- Bygget React-frontenden med Vite
- Deployet React-frontenden på vores DigitalOcean-server
- Konfigureret Caddy til at servere React-frontenden
- Brugt Caddy til at sende `/api` og `/auth` requests videre til vores backend
- Oprettet en GitHub Actions workflow til automatisk deployment af frontenden
- Konfigureret frontenden til automatisk at blive bygget og deployet ved frontend-ændringer på `master`

### Resultat

Ved slutningen af uge 4 har Training App fået mere organiseret styling gennem CSS Modules, responsive layouts og mulighed for at skifte mellem dark og light theme.

React-frontenden er samtidig blevet deployet på **trainingappexam.dk** sammen med vores eksisterende backend.

Frontend-ændringer kan nu automatisk blive bygget og deployet gennem vores GitHub Actions workflow.

---