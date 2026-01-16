```mermaid
graph TD
    subgraph Client [Warstwa Klienta]
        User["Użytkownik<br>(Przeglądarka Web)"]
    end

    subgraph Frontend [Aplikacja Frontend]
        App["React / Vue.js<br>Interfejs i Wyszukiwanie"]
    end

    subgraph Backend [Firebase Services]
        Auth["Authentication<br>(Logowanie)"]
        DB["Firestore<br>(Baza Danych)"]
        Func[Functions]
    end

    User --> App
    App --> Auth
    App --> DB
    App --> Func
```
