# GymTrack PL — instrukcje dla Claude

## O projekcie
GymTrack PL to aplikacja webowa (PWA) do planowania i zapisywania treningów siłowych, używana głównie na iPhone'ach (Safari → „Do ekranu początkowego”). Udostępniana kilku znajomym.

## Zasady
- Odpowiadaj i pisz opisy zmian **po polsku**, prostym językiem (właściciel nie jest programistą).
- Cała aplikacja jest w jednym pliku `index.html` (Tailwind z CDN, czysty JavaScript, bez kroku budowania). Nie dodawaj frameworków ani narzędzi budujących bez wyraźnej prośby.
- Dane użytkowników są w `localStorage` (klucze `gymtrack_pl_profiles_v1` i `gymtrack_pl_profile_data_<id>`). Każda zmiana struktury danych musi być wstecznie zgodna — nie wolno zgubić zapisanych treningów.
- Projektuj pod telefon (iPhone, wąski ekran, obsługa kciukiem, safe-area).
- Usuwanie danych zawsze z potwierdzeniem.
- Zmiany rób na osobnej gałęzi i otwieraj pull request — nie wypychaj bezpośrednio na `main`.
