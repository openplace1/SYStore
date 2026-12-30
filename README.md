# SYStore

Repozytorium aplikacji sklepu **SYStore** rodziny systemów SYtem. Każda platforma ma swój folder,
swój klucz podpisu i swój skrypt publikacji; format jest wspólny (`@format 2`: `INDEX.TXT`,
podpis P-256 `INDEX.SIG`, sumy SHA-256, `APP.CFG`).

| Folder | System | Adres w konfiguracji sklepu |
| --- | --- | --- |
| [`pc/`](pc/) | SYtem (x86-64), programy `*.BIN` | `/Store/REPOS.CFG`: `https://raw.githubusercontent.com/openplace1/SYStore/main/pc/` |
| [`esp32/`](esp32/) | SYmbedded (ESP32, Cheap Yellow Display), programy `*.SY` | `/sytem/repos.cfg`: `https://raw.githubusercontent.com/openplace1/SYStore/main/esp32/` |

Foldery są generowane (SYtem: `tools/publish_store.py`, SYmbedded: `tools/publish_store.py --push`);
nie zmieniaj ich ręcznie, bo podpis przestanie pasować. Każda publikacja zmienia tylko swój folder.
Licencja: [LICENSE](LICENSE).

---

The app repository of SYStore, the app store of the SYtem family: `pc/` for SYtem, `esp32/` for
SYmbedded, each signed with its own key. Generated.
