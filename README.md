# Lekturnik - Osobisty indeks lektur

Natywna aplikacja mobilna na system Android stworzona w języku Java, służąca do katalogowania opracowań lektur szkolnych, porządkowania motywów literackich oraz powtórek przed maturą — w pełni offline.

## Główne funkcje

- **Karty opracowań lektur:** Przechowywanie pełnej charakterystyki utworu — tytuł, autor, epoka literacka, geneza, czas i miejsce akcji, rodzaj (i gatunek), budowa, bohaterowie, streszczenie, motywy, pytania jawne oraz tagi.
- **Zarządzanie epokami, motywami i tagami:** Tworzenie własnych epok z licznikami przypisanych lektur oraz definiowanie listy motywów i tagów z opisami i szybkim wyborem za pomocą pól wyboru (checkboxów).
- **Zaawansowane filtrowanie i sortowanie:** Wyszukiwanie po tytule, autorze, motywie, tagu lub bohaterach, filtrowanie po epoce, wielokrotny wybór motywów i tagów oraz sortowanie (od najnowszych, Tytuł A–Z, Autor A–Z).
- **Czytelnia (gry literackie):**
  - **Pojedynek Literacki:** Dynamiczny quiz na czas (45 sekund, 3 pióra życia, mnożnik punktów x1–x4 za serię trafień) z zapisem rekordu, generowany automatycznie z zapisanych lektur.
  - **Szyfr Pisarza:** Gra słowna z polską klawiaturą ekranową polegająca na odgadywaniu ukrytych tytułów, motywów i miejsc akcji, zanim skończy się atrament w kałamarzu.
- **Kopia zapasowa .json:** Eksport i przywracanie całej bazy lektur oraz epok do pliku `.json` w folderze Pobrane — pełna odporność na odinstalowanie aplikacji lub zmianę telefonu.
- **Tryb jasny i ciemny:** Biblioteczna paleta barw (pergamin, sepia i skóra introligatorska) w wariancie dziennym oraz nocnym.
- **Automatyczne aktualizacje z GitHub Releases (Wi-Fi):** Ciche sprawdzanie nowych wydań v1.x podczas uruchamiania aplikacji wyłącznie przy połączeniu przez Wi-Fi oraz możliwość bezpośredniego pobrania bliźniaczej aplikacji *Atlas roślin*.

## Technologie i architektura

- **Język:** Java (Android SDK)
- **Interfejs użytkownika:** Material Design 3, BottomNavigationView, RecyclerView, szeryfowa typografia i stylizowane pergaminowe okna dialogowe
- **Baza danych:** Lokalna baza SQLite (`SQLiteOpenHelper`) z automatyczną obsługą migracji schematu między kolejnymi wersjami aplikacji
- **Format kopii zapasowych:** `org.json` + `MediaStore.Downloads` / Storage Access Framework

## Autor

- Henryk
- [github.com/edHITS](https://github.com/edHITS)
