<!-- header:start -->
<h1 align="center">OpenPayments</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpayments"><img src="docs/readme/icon.png" alt="OpenPayments" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Budżet domowy ze skanowaniem paragonów – widzisz, na co naprawdę idą pieniądze.</strong><br>
  <em>A household budget with receipt scanning – see where your money really goes.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpayments"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenPayments?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 8+" src="https://img.shields.io/badge/Android-8%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="OpenPayments – Miesiąc (Android)" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="OpenPayments – Transakcje (Android)" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenPayments – Budżety (Android)" width="260">
</p>
<!-- header:end -->

Aplikacja do kontroli wydatków inspirowana [Sumply](https://www.sumply.pl/): ręczne wpisy, skanowanie paragonów,
automatyczna kategoryzacja, budżety z ostrzeżeniami, płatności cykliczne i statystyki. Działa w pełni offline.

## Funkcje
| Funkcja | Realizacja |
|---|---|
| Ręczne wpisy wydatków i przychodów | `EditTransactionScreen` |
| Skan paragonu (sklep, data, suma, **lista pozycji**) | skaner dokumentów ML Kit, własne kadrowanie i prostowanie perspektywy (`DocumentDetector`), ML Kit Text Recognition (na urządzeniu) + `ReceiptParser` |
| Zdjęcie paragonu przy transakcji | plik w `files/receipts`, podgląd pełnoekranowy |
| Automatyczna kategoryzacja, „poprawiasz raz — pamięta” | `Categorizer` + tabela `category_rules` |
| Budżety (ogólny i per kategoria) + powiadomienia przed przekroczeniem | `BudgetsScreen`, `Notifier` |
| Subskrypcje / płatności cykliczne, automatyczne księgowanie i przypomnienia | `SubscriptionsScreen`, `DailyWorker` (WorkManager) |
| Statystyki: 6 miesięcy, tempo wydatków, kategorie m/m, top sklepy | `StatsScreen`, własne wykresy na Canvas |
| Eksport CSV, kopia zapasowa JSON, własne kategorie, motyw jasny/ciemny | `SettingsScreen`, `Backup` |
| Blokada aplikacji (biometria / PIN telefonu) | `MainActivity`, androidx.biometric |
| Ranking produktów z paragonów | `StatsScreen`, zapytanie `observeProducts` |
| Automatyczne aktualizacje przez redzikowski.com | `update/Updates.kt` |
| Rozwijanie skrótów z paragonów, polskie znaki, grupy produktów, nauka z poprawek | `ProductDictionary`, tabela `product_aliases` |
| Import historii z banku (CSV): rozpoznanie banku, kolumn, kodowania, dat i kwot, czyszczenie nazw, duplikaty z paragonami, własne tabele | `domain/bank/` (`BankStatement`, `MerchantName`, `ImportPlanner`), `ImportScreen` |

Poza zakresem (wymaga serwera albo oficjalnych API sieci handlowych): integracje z Lidl Plus/Biedronką/Żabką
oraz budżet współdzielony między kontami.

## Architektura
- **Kotlin + Jetpack Compose, Material 3 Expressive (Android 16)**: kolory z tapety, MotionScheme.expressive, LargeFlexibleTopAppBar, ShortNavigationBar, FloatingActionButtonMenu, SegmentedListItem, MaterialShapes; jedna aktywność, Navigation Compose
- **Room** (SQLite): `Category`, `Transaction`, `ReceiptItem`, `Budget`, `Subscription`, `CategoryRule`
- `Repository` z logiką domenową, `MainViewModel` z `StateFlow` dla UI
- Kwoty w groszach (`Long`), daty jako epoch day
- `ReceiptScanner` przycina paragon i prostuje perspektywę (`DocumentDetector`, `ReceiptImage`), czyta kilka wariantów obrazu, `OcrLayout` skleja linie OCR w wiersze z poprawką na przekrzywienie, a `ReceiptParser` wyciąga dane i wybierany jest wariant, w którym suma pozycji zgadza się z sumą paragonu

```
app/src/main/java/pl/openpayments/
├── data/      encje, DAO, baza, repozytorium, ustawienia
├── domain/    parser paragonów, OCR, kategoryzacja, formatowanie kwot, import CSV z banku (bank/)
├── notify/    kanały powiadomień, dzienny worker
├── update/    aktualizator (SHA-256 + weryfikacja certyfikatu)
└── ui/        motyw, komponenty, wykresy, ekrany
```

## Aktualizacje i wydania
Aplikacja pyta `redzikowski.com/api/releases/repos/BlackSingularities/OpenPayments/releases/latest`,
pobiera `OpenPayments.apk` i sprawdza sumę SHA-256, nazwę pakietu, numer wersji oraz certyfikat podpisu.
Dopiero potem instaluje plik przez `PackageInstaller`.

Wydanie: podbij `VERSION`, dopisz sekcję w `CHANGELOG.md`, a potem `git tag vX.Y.Z && git push origin vX.Y.Z`.
GitHub Actions zbuduje i podpisze APK (sekrety `SIGNING_KEY`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_PASSWORD`),
sprawdzi certyfikat i opublikuje wydanie.

## Budowanie
Wymagania: JDK 17 i Android SDK 36 (ścieżka w `local.properties`).
```
./gradlew assembleDebug        # APK: app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest    # testy parsera, kwot, kategoryzacji, kopii i aktualizatora
```

---
Adam Rędzikowski · [redzikowski.com](https://redzikowski.com) · kontakt@redzikowski.com

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenPayments – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openpayments">redzikowski.com/portfolio/openpayments</a></p>
<!-- posters:end -->
