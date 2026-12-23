# Matma na GitHub Pages

Strona zawiera 50 lekcji i Pewniaki. Domyślnie działa jako gość. Synchronizacja obejmuje oznaczenia ukończonych zadań, w tym cofnięcie oznaczenia. Odpowiedzi robocze i motyw nie są synchronizowane.

## Uruchomienie

1. Wejdź na https://console.firebase.google.com/ i utwórz osobny projekt. Google Analytics jest opcjonalne. Dodaj aplikację internetową ikoną </>. Firebase Hosting nie jest potrzebny.
2. W ustawieniach projektu, w sekcji Twoje aplikacje, wybierz konfigurację SDK. Skopiuj cały obiekt od pierwszej klamry do ostatniej z deklaracji firebaseConfig. W pliku firebase-config.js zastąp nim słowo null. Zachowaj początek window.matmaConfig = oraz końcowy średnik. To publiczne ustawienia aplikacji. Nigdy nie wstawiaj klucza prywatnego ani pliku konta usługi.
3. W Authentication → Sign-in method włącz Google, wybierz adres pomocy technicznej i zapisz. W Authentication → Settings → Authorized domains dodaj swoją domenę, np. jan.github.io bez https i bez nazwy repozytorium. Przy własnej domenie dodaj również ją. Do izolacji logowania używaj domeny, na której publikujesz wyłącznie zaufane strony.
4. W Firestore Database utwórz bazę (default) w trybie produkcyjnym. Wybierz lokalizację, np. w UE. W zakładce Rules zastąp reguły zawartością firestore.rules i kliknij Publish. Samo wrzucenie pliku na GitHub nie aktywuje reguł. Użyj osobnego projektu, aby nie zmienić dostępu do innych aplikacji.
5. Wgraj index.html oraz firebase-config.js obok siebie do katalogu głównego repozytorium. W Settings → Pages wybierz Deploy from a branch, main i /(root). Zapisz. Adres strony będzie miał postać https://jan.github.io/matma/ dla repozytorium matma.
6. Otwórz stronę przez HTTPS. Wybierz Moje konto → Zaloguj się przez Google. Oznacz zadanie jako ukończone. Po zakończeniu zapisu sprawdź to samo konto na telefonie, cofnij oznaczenie i sprawdź komputer. Na drugim koncie wyniki powinny być osobne. Gdy pojawi się auth/unauthorized-domain, sprawdź krok 3.

## Przed udostępnieniem

- Sprawdź prawa do publicznego rozpowszechniania zadań i ilustracji. Dodaj informację o prywatności i kontakt do administratora. Firebase Authentication obsługuje konto Google, a Firestore zawiera mapę numerów zadań i stanów ukończenia w progress/UID. Usunięcie konta z Authentication nie usuwa automatycznie dokumentu w Firestore.
- Monitoruj limity użycia Firebase. Synchronizacja korzysta z jednego dokumentu na użytkownika i aktywnego nasłuchiwania zmian. Przy sprzecznych zmianach tego samego zadania rozstrzyga ostatni zapis w bazie.
- Na współdzielonym komputerze wyloguj się po nauce. Postęp gościa jest wspólny dla profilu przeglądarki w obrębie domeny. Przycisk dodawania postępu gościa kopiuje ukończone zadania z bieżącej strony bez usuwania zapisu lokalnego. Dane z osobnego pliku Matma.html nie przechodzą automatycznie na domenę GitHub Pages.
