# System Zarządzania Biblioteką

Zaawansowana aplikacja desktopowa do zarządzania zasobami bibliotecznymi, zbudowana w oparciu o nowoczesny stos technologiczny. Projekt łączy wydajność warstwy desktopowej **Electron** z szybkością **Vite** oraz nowoczesnym interfejsem w **React 19**.

## 🚀 Technologie

Aplikacja wykorzystuje następujące rozwiązania:

- **Frontend:** [React 19](https://react.dev/)
- **Build Tool:** [Vite 5](https://vitejs.dev/)
- **Desktop Runtime:** [Electron 41](https://www.electronjs.org/)
- **Backend:** Node.js (zlokalizowany w folderze `/backend`)
- **Automatyzacja:** [Electron Forge](https://www.electronforge.io/)
- **Narzędzia pomocnicze:** `concurrently` (równoległe uruchamianie procesów)

## 📁 Struktura Projektu

```text
system-zarzadzania-biblioteka/
├── backend/                # Logika serwerowa i baza danych
├── src/                    # Kod źródłowy Frontendu (React)
│   ├── main.js             # Główny proces Electrona
│   ├── preload.js          # Skrypt preload
│   ├── renderer.jsx        # Główny punkt wejścia Reacta
│   └── index.html          # Szablon HTML
├── vite.main.config.mjs    # Konfiguracja Vite dla procesu głównego
├── vite.renderer.config.mjs # Konfiguracja Vite dla procesora renderowania
├── forge.config.js         # Konfiguracja Electron Forge
└── package.json            # Metadane i skrypty projektu
```
🛠️ Instalacja i Konfiguracja
Klonowanie repozytorium

```Bash
git clone <url-repozytorium>
cd system-zarzadzania-biblioteka
```
Instalacja zależności
Upewnij się, że masz zainstalowany Node.js, a następnie wykonaj:

```Bash
npm install
```

🖥️ Uruchamianie
Aplikacja jest skonfigurowana tak, aby uruchamiać backend oraz okno Electrona jednocześnie za pomocą jednego polecenia:

```Bash
npm start
```
Skrypt ten wykorzystuje pakiet concurrently do równoległego odpalenia serwera Node.js oraz środowiska deweloperskiego Electron Forge.

📦 Budowanie Aplikacji (Dystrybucja)
Aby przygotować gotową paczkę instalacyjną (np. .exe dla Windows lub .deb dla Linux):

```Bash
npm run make
```
Gotowe pliki zostaną wygenerowane w folderze out/.

📜 Skrypty

npm start – Uruchamia backend i frontend w trybie deweloperskim.

npm run package – Przygotowuje pliki aplikacji do dystrybucji.

npm run make – Tworzy instalator aplikacji.

npm run lint – Uruchamia sprawdzanie składni (jeśli skonfigurowano).