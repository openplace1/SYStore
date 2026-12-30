# SYStore

Repozytorium aplikacji sklepu **SYStore** systemu SYtem. SYStore pobiera stąd aplikacje przez
`https://raw.githubusercontent.com/openplace1/SYStore/main/` (wpis w `/Store/REPOS.CFG`).

Ten katalog jest generowany przez `tools/publish_store.py` w repozytorium SYtem; nie zmieniaj go
ręcznie, bo następna publikacja nadpisze zmiany.

## Zawartość

- `INDEX.TXT` – lista aplikacji: `ID PROGRAM.BIN SHA256 PLIK:SHA256...`, `@format 2`, `@serial`
- `INDEX.SIG` – podpis ECDSA P-256 (SHA-256, DER) pliku `INDEX.TXT`
- `LICENSE` – wolno używać i rozdawać bez zmian
- `ID/` – dla każdej aplikacji: `APP.CFG` (opis, kategoria, uprawnienia), program `*.BIN`,
  `LOGO.BMP` i zrzuty ekranu `SHOT*.BMP`

SYStore sprawdza podpis kluczem publicznym z `/Store/REPOS.CFG`, nie przyjmuje indeksu ze
starszym `@serial` niż ostatnio widziany i instaluje tylko pliki o sumach SHA-256 z indeksu.

## Klucz publiczny

```
040e10e9e0bd82d439c43659873f3b974730ea3a62e2fd5893a96d6dba820b2bd46fc7ec72662bf52d220029349b120518775d2e50f2ecf319b38152ef96bfeaa4
```

---

The app repository of SYStore, the app store of SYtem. Generated; signed with the key above.
