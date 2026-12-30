# SYStore dla SYtem (PC)

Aplikacje SYtemu (x86-64). SYStore pobiera je przez
`https://raw.githubusercontent.com/openplace1/SYStore/main/pc/` (wpis w `/Store/REPOS.CFG`).

- `INDEX.TXT` – lista aplikacji: `ID PROGRAM.BIN SHA256 PLIK:SHA256...`, `@format 2`, `@serial`
- `INDEX.SIG` – podpis ECDSA P-256 (SHA-256, DER) pliku `INDEX.TXT`
- `ID/` – dla każdej aplikacji: `APP.CFG` (opis, kategoria, uprawnienia), program `*.BIN`,
  `LOGO.BMP` i zrzuty ekranu `SHOT*.BMP`

SYStore sprawdza podpis kluczem publicznym z `/Store/REPOS.CFG`, nie przyjmuje indeksu ze
starszym `@serial` niż ostatnio widziany i instaluje tylko pliki o sumach SHA-256 z indeksu.

## Klucz publiczny

```
040e10e9e0bd82d439c43659873f3b974730ea3a62e2fd5893a96d6dba820b2bd46fc7ec72662bf52d220029349b120518775d2e50f2ecf319b38152ef96bfeaa4
```
