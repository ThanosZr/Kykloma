# Kykloma · Εκτελέσιμο: build και εκτέλεση / Executable: build and run (T014-A)

Ελληνικά πρώτα, English below. Τεχνικό αρχείο: `KYKLOMA_T014_A_PACKAGE.md`. Αποφάσεις: D194–D199 στο `KYKLOMA_DECISIONS_03.md`.

## Ελληνικά

### Τι είναι
Ένα εκτελέσιμο του Kykloma για Windows, macOS ή Linux, φτιαγμένο με PyInstaller. Δεν χρειάζεται εγκατεστημένη Python ούτε Git για να τρέξει. Με έναν Chromium browser στον υπολογιστή (Google Chrome, Microsoft Edge, Chromium ή Brave) το Kykloma ανοίγει σε αυτόν ως παράθυρο εφαρμογής, με νέο προσωρινό profile σε κάθε εκκίνηση. Χωρίς Chromium ανοίγει σε καρτέλα του προεπιλεγμένου browser (Firefox, Safari κ.ά.) και το λέει (USER D256). Το δικό του παράθυρο του Kykloma (pywebview) δεν είναι ακόμη μέσα στο εκτελέσιμο· υπάρχει από τον πηγαίο κώδικα με `requirements-window.txt` και `--window`.

Είναι **δοκιμαστικό build, όχι έκδοση**: δεν είναι υπογεγραμμένο, δεν έχει ακόμη renderer PDF (μένει εκτός μέχρι τον έλεγχο της άδειάς του) και το ίδιο το Kykloma διανέμεται με την άδεια MIT (`LICENSE.txt` δίπλα στο εκτελέσιμο, USER D215).

### Έτοιμο build από το CI
Σε κάθε push σε `lab-kykloma-*` το workflow «Kykloma package build» φτιάχνει ένα build για κάθε σύστημα και το κρατά 14 ημέρες ως artifact: GitHub → Actions → «Kykloma package build» → το run → Artifacts → `kykloma-package-windows-latest`, `kykloma-package-macos-latest` ή `kykloma-package-ubuntu-22.04`. Μέσα υπάρχει το `Kykloma-<έκδοση>-<σύστημα>-<αρχιτεκτονική>.zip` (ή `.tar.gz` για Linux), το `.sha256` του και το `build-report.json`. Για να το κατεβάσεις χρειάζεσαι λογαριασμό GitHub.

### Φτιάξε το μόνος σου
Κάθε σύστημα φτιάχνει μόνο για τον εαυτό του (το PyInstaller δεν κάνει cross-build): σε Windows για Windows, σε Mac για την αρχιτεκτονική του Mac, σε Linux για Linux.

1. Python 3.11, 3.12 ή 3.13 (Windows/macOS: από python.org· Linux: η Python της διανομής με το `venv`, π.χ. `sudo apt install python3-venv`).
2. Πάρε τον κώδικα: `git clone https://github.com/ThanosZr/M-KyKloMA.git` και `cd kykloma` (ή κατέβασε το ZIP του branch από το GitHub και άνοιξέ το).
3. Ένα ξεχωριστό περιβάλλον για το εργαλείο build:
   - Windows: `py -3.12 -m venv .venv` και `.venv\Scripts\activate`
   - macOS/Linux: `python3 -m venv .venv` και `source .venv/bin/activate`
4. Το καρφιτσωμένο εργαλείο build (ο pip ελέγχει το SHA-256 κάθε αρχείου):
   `python -m pip install --only-binary=:all: --require-hashes -r tools/requirements-build.txt`
5. Build: `python tools/build_app.py --archive`
   Το αποτέλεσμα είναι στο `dist/Kykloma/` (μέσα το `Kykloma.exe`, το `Kykloma` ή το `Kykloma.app`, μαζί με `README.txt`, `THIRD_PARTY_NOTICES.txt`, `licenses/` και `BUILD-INFO.json`) και το archive στο `dist/`.
6. Προαιρετικά: `python tools/build_app.py --measure` μετρά την εκκίνηση του πακέτου και του κώδικα στον ίδιο υπολογιστή (ανοίγει και κλείνει μερικές φορές ένα παράθυρο). Σε Linux χωρίς οθόνη: `xvfb-run -a python tools/build_app.py --measure`.

Το build σταματά με μήνυμα αν: λείπει το σωστό PyInstaller· βρεθεί native βιβλιοθήκη χωρίς καταγεγραμμένη άδεια ή βιβλιοθήκη GPL (readline, gdbm)· μπει στο πακέτο κάτι που δεν πρέπει (renderer PDF, ιδιωτικά δεδομένα, tests, fixtures)· ή αποτύχει ο έλεγχος του πακέτου (`--package-check`).

### Εκτέλεση
- **Windows:** άνοιξε το ZIP (δεξί κλικ → «Εξαγωγή όλων»), μετά διπλό κλικ στο `Kykloma\Kykloma.exe`. Το SmartScreen μπορεί να πει «Τα Windows προστάτευσαν τον υπολογιστή σας»: «Περισσότερες πληροφορίες» → «Εκτέλεση οπωσδήποτε». Μόνο για αντίγραφο που έφτιαξες εσύ ή κατέβασες από το Actions του repository.
- **macOS:** άνοιξε το ZIP (διπλό κλικ), μετά διπλό κλικ στο `Kykloma/Kykloma.app`. Την πρώτη φορά το macOS λέει ότι δεν μπορεί να επαληθεύσει το «Kykloma»: Ρυθμίσεις συστήματος → Απόρρητο και ασφάλεια → «Open Anyway» (macOS 15 και νεότερα)· σε macOS 14 και παλαιότερα, Control-κλικ στο `Kykloma.app` → Άνοιγμα. Η υπογραφή είναι μόνο ad hoc, χωρίς notarization. Το build του CI είναι για Apple silicon (arm64)· για Mac με Intel φτιάξ' το σε εκείνο τον Mac.
- **Linux:** `tar xzf Kykloma-*-linux-x64.tar.gz` και `./Kykloma/Kykloma`. Το build του CI θέλει glibc 2.35 ή νεότερη (Ubuntu 22.04, Debian 12, Fedora 36 και μετά).

Τα δεδομένα σου μένουν στον φάκελο δεδομένων του λογαριασμού σου (Windows `%LOCALAPPDATA%\Kykloma`, macOS `~/Library/Application Support/Kykloma`, Linux `~/.local/share/Kykloma`), όχι στον φάκελο του προγράμματος, και είναι τα ίδια με του Kykloma από τον κώδικα. Αν σβήσεις τον φάκελο του προγράμματος, τα δεδομένα μένουν.

### Τι δεν κάνει ακόμη
- Προβολή PDF: ο PDF viewer λέει ότι το πακέτο δεν έχει renderer· το PDF κατεβαίνει κανονικά. Για προβολή, τρέξε `python run.py` από τον κώδικα.
- Υπογραφή (Authenticode, Apple Developer ID, notarization): θέλει λογαριασμούς του ιδιοκτήτη· δεν έχει γίνει.
- Δεν έχει γίνει δοκιμή σε «καθαρό» υπολογιστή με φυσικό χρήστη. Ό,τι έχει δοκιμαστεί είναι στο `KYKLOMA_T014_A_PACKAGE.md`.

## English

### What it is
A Kykloma executable for Windows, macOS or Linux, built with PyInstaller. It needs no installed Python and no Git. With a Chromium browser on the computer (Google Chrome, Microsoft Edge, Chromium or Brave), Kykloma opens in it as an app window, with a new temporary profile at every start. Without one, it opens in a tab of the default browser (Firefox, Safari, …) and says so (USER D256). Kykloma's own window (pywebview) is not inside the executable yet; it is available from a source checkout with `requirements-window.txt` and `--window`.

It is **a test build, not a release**: unsigned, without a PDF renderer yet (left out until its licence check), and Kykloma itself is under the MIT licence (`LICENSE.txt` beside the executable, USER D215).

### A ready build from CI
On every push to `lab-kykloma-*` the "Kykloma package build" workflow builds once per system and keeps the result for 14 days as an artifact: GitHub → Actions → "Kykloma package build" → the run → Artifacts → `kykloma-package-windows-latest`, `kykloma-package-macos-latest` or `kykloma-package-ubuntu-22.04`. It holds `Kykloma-<version>-<system>-<arch>.zip` (`.tar.gz` for Linux), its `.sha256` and `build-report.json`. Downloading needs a GitHub account.

### Build it yourself
Each system builds for itself only (PyInstaller does not cross-build): Windows for Windows, a Mac for that Mac's architecture, Linux for Linux.

1. Python 3.11, 3.12 or 3.13 (Windows/macOS: from python.org; Linux: the distribution's Python with `venv`, e.g. `sudo apt install python3-venv`).
2. Get the source: `git clone https://github.com/ThanosZr/M-KyKloMA.git` and `cd kykloma` (or download the branch's ZIP from GitHub and unpack it).
3. A separate environment for the build tool:
   - Windows: `py -3.12 -m venv .venv` and `.venv\Scripts\activate`
   - macOS/Linux: `python3 -m venv .venv` and `source .venv/bin/activate`
4. The pinned build tool (pip checks the SHA-256 of every file):
   `python -m pip install --only-binary=:all: --require-hashes -r tools/requirements-build.txt`
5. Build: `python tools/build_app.py --archive`
   The result is `dist/Kykloma/` (`Kykloma.exe`, `Kykloma` or `Kykloma.app`, with `README.txt`, `THIRD_PARTY_NOTICES.txt`, `licenses/` and `BUILD-INFO.json`), and the archive in `dist/`.
6. Optional: `python tools/build_app.py --measure` measures the start-up of the package and of the source on the same computer (it opens and closes a window a few times). On Linux without a display: `xvfb-run -a python tools/build_app.py --measure`.

The build stops with a message when: the pinned PyInstaller is missing; a native library has no recorded licence, or is a GPL library (readline, gdbm); something that must not be in a package is in it (PDF renderer, private data, tests, fixtures); or the package check (`--package-check`) fails.

### Run it
- **Windows:** unpack the ZIP (right-click → "Extract All"), then double-click `Kykloma\Kykloma.exe`. SmartScreen may say "Windows protected your PC": "More info" → "Run anyway". Only for a copy you built or downloaded from the repository's Actions.
- **macOS:** unpack the ZIP (double-click), then double-click `Kykloma/Kykloma.app`. The first time macOS says it cannot verify "Kykloma": System Settings → Privacy & Security → "Open Anyway" (macOS 15 and later); on macOS 14 and earlier, Control-click `Kykloma.app` → Open. The app is signed ad hoc only and not notarized. The CI build is for Apple silicon (arm64); for an Intel Mac, build it on that Mac.
- **Linux:** `tar xzf Kykloma-*-linux-x64.tar.gz` and `./Kykloma/Kykloma`. The CI build needs glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36 and later).

Your data stays in your account's application-data folder (Windows `%LOCALAPPDATA%\Kykloma`, macOS `~/Library/Application Support/Kykloma`, Linux `~/.local/share/Kykloma`), not in the program's folder, and is the same as for Kykloma run from the source. Deleting the program's folder leaves the data.

### Not yet
- PDF preview: the PDF viewer says the package has no renderer; the PDF still downloads. For previews, run `python run.py` from the source.
- Signing (Authenticode, Apple Developer ID, notarization): needs the owner's accounts; not done.
- No test on a "clean" computer with a physical user yet. What was tested is in `KYKLOMA_T014_A_PACKAGE.md`.
