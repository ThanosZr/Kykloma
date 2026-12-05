Kykloma {version} for {system} - README / ΔΙΑΒΑΣΕ ΜΕ
Built from commit {commit}. Runs on: {built_for}.

==============================  ENGLISH  ==============================

What this is
  A test build of Kykloma, the offline-first study workspace for NTUA ECE students.
  It is not a release. No licence for redistributing Kykloma has been chosen yet.

Start
  Windows: in this folder, double-click Kykloma.exe.
  macOS:   in this folder, double-click Kykloma.app (you may move it to Applications).
  Linux:   in this folder, run ./Kykloma (or double-click it in your file manager).
  Kykloma opens as an app window of a Chromium browser that is already on this computer:
  Google Chrome, Microsoft Edge, Chromium or Brave. One of them must be installed.
  Each start uses a new, temporary browser profile; your browser's own profile is not used.
  Nothing else is needed: no Python, no Git.

This app is not signed
  Windows: SmartScreen may show "Windows protected your PC". Choose "More info", then
    "Run anyway". Do this only for a copy that you built yourself or downloaded from the
    Kykloma repository's GitHub Actions run.
  macOS: the first time, macOS may say that it cannot verify "Kykloma". Open
    System Settings > Privacy & Security, scroll down and press "Open Anyway"
    (macOS 15 and later). On macOS 14 and earlier: Control-click Kykloma.app > Open.
    The app is signed ad hoc only and is not notarized by Apple.
  Linux: there is no signature check. If the file manager does not start it, make sure it
    is executable (chmod +x Kykloma).

Your data
  Kykloma keeps your data in your account's application-data folder, not in this folder:
    Windows %LOCALAPPDATA%\Kykloma, macOS ~/Library/Application Support/Kykloma,
    Linux ~/.local/share/Kykloma (or $XDG_DATA_HOME/Kykloma).
  Deleting this folder removes the program, not your data. The same data folder is used
  by Kykloma run from its source folder.

Not in this build
  PDF preview: the PDF renderer is left out until its licence is checked, and nothing is
  installed into this folder. The PDF viewer says so; you can still download a PDF. To
  view PDFs, run Kykloma from its source folder (python run.py).
  KaTeX and the NTUA ECE thesis template are fetched only when you press their "Install"
  button, into your data folder, as in the source version.

Licences
  THIRD_PARTY_NOTICES.txt lists the components of this build and their licences; the
  licence texts are in the licenses folder. BUILD-INFO.json records how it was built.

==============================  ΕΛΛΗΝΙΚΑ  ==============================

Τι είναι
  Δοκιμαστικό build του Kykloma, του offline-first χώρου μελέτης για φοιτητές της ΣΗΜΜΥ ΕΜΠ.
  Δεν είναι έκδοση (release). Δεν έχει επιλεγεί ακόμη άδεια αναδιανομής για το Kykloma.

Εκκίνηση
  Windows: σε αυτόν τον φάκελο, διπλό κλικ στο Kykloma.exe.
  macOS:   σε αυτόν τον φάκελο, διπλό κλικ στο Kykloma.app (μπορείς να το μεταφέρεις στις Εφαρμογές).
  Linux:   σε αυτόν τον φάκελο, τρέξε ./Kykloma (ή διπλό κλικ από τη διαχείριση αρχείων).
  Το Kykloma ανοίγει ως παράθυρο εφαρμογής ενός Chromium browser που υπάρχει ήδη στον
  υπολογιστή: Google Chrome, Microsoft Edge, Chromium ή Brave. Ένας από αυτούς χρειάζεται.
  Κάθε εκκίνηση έχει νέο, προσωρινό profile· το profile του browser σου δεν χρησιμοποιείται.
  Δεν χρειάζεται τίποτε άλλο: ούτε Python ούτε Git.

Η εφαρμογή δεν είναι υπογεγραμμένη
  Windows: το SmartScreen μπορεί να δείξει «Τα Windows προστάτευσαν τον υπολογιστή σας»
    (Windows protected your PC). Πάτα «Περισσότερες πληροφορίες» (More info) και μετά
    «Εκτέλεση οπωσδήποτε» (Run anyway). Μόνο για αντίγραφο που
    έφτιαξες μόνος σου ή κατέβασες από το GitHub Actions του repository του Kykloma.
  macOS: την πρώτη φορά το macOS μπορεί να πει ότι δεν μπορεί να επαληθεύσει το «Kykloma».
    Άνοιξε Ρυθμίσεις συστήματος > Απόρρητο και ασφάλεια, κατέβα χαμηλά και πάτα
    το κουμπί «Open Anyway» / «Άνοιγμα οπωσδήποτε» (macOS 15 και νεότερα). Σε macOS 14 και παλαιότερα:
    Control-κλικ στο Kykloma.app > Άνοιγμα. Η υπογραφή είναι μόνο ad hoc, χωρίς notarization.
  Linux: δεν υπάρχει έλεγχος υπογραφής. Αν δεν ξεκινά από τη διαχείριση αρχείων, έλεγξε ότι
    είναι εκτελέσιμο (chmod +x Kykloma).

Τα δεδομένα σου
  Το Kykloma κρατά τα δεδομένα σου στον φάκελο δεδομένων εφαρμογών του λογαριασμού σου, όχι εδώ:
    Windows %LOCALAPPDATA%\Kykloma, macOS ~/Library/Application Support/Kykloma,
    Linux ~/.local/share/Kykloma (ή $XDG_DATA_HOME/Kykloma).
  Αν σβήσεις αυτόν τον φάκελο, φεύγει το πρόγραμμα, όχι τα δεδομένα σου. Τον ίδιο φάκελο
  δεδομένων χρησιμοποιεί και το Kykloma όταν τρέχει από τον φάκελο του κώδικα.

Τι δεν περιέχει αυτό το build
  Προβολή PDF: ο renderer PDF μένει εκτός μέχρι να ελεγχθεί η άδειά του, και σε αυτόν τον
  φάκελο δεν εγκαθίσταται τίποτα. Ο PDF viewer το λέει· ένα PDF μπορείς πάντα να το
  κατεβάσεις. Για προβολή PDF, τρέξε το Kykloma από τον φάκελο του κώδικα (python run.py).
  Το KaTeX και το πρότυπο διπλωματικής ΣΗΜΜΥ κατεβαίνουν μόνο όταν πατήσεις το κουμπί
  «Εγκατάσταση» τους, στον φάκελο δεδομένων σου, όπως και στην έκδοση από τον κώδικα.

Άδειες
  Το THIRD_PARTY_NOTICES.txt γράφει τα μέρη αυτού του build και τις άδειές τους· τα κείμενα
  των αδειών είναι στον φάκελο licenses. Το BUILD-INFO.json γράφει πώς φτιάχτηκε.
