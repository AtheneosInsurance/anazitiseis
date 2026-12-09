# Έξυπνες Αναζητήσεις Outlook — ATHENEOS

Εσωτερική εφαρμογή (ένα αρχείο `index.html`) που βρίσκει σε κάθε γραμματοκιβώτιο Microsoft 365:

1. **Δεν μου έχουν απαντήσει** — email που έστειλα και δεν ήρθε απάντηση (ασφαλιστικές / συνεργάτες / πελάτες).
2. **Δεν έχω απαντήσει** — email που ήρθαν σε εμένα και δεν έχω απαντήσει.
3. **Αναζήτηση λέξεων** — π.χ. «ανανέωση» από ασφαλιστικές τις τελευταίες 30 ημέρες.

Κάθε αποτέλεσμα έχει κουμπί «Άνοιγμα» που ανοίγει το email στο Outlook στο web. Οι ομάδες, οι αναζητήσεις και οι αποκλεισμοί αλλάζουν από την ίδια την εφαρμογή.

Ο κάθε υπάλληλος συνδέεται με τον δικό του λογαριασμό και βλέπει **μόνο** το δικό του γραμματοκιβώτιο. Δεν υπάρχει server: τα email διαβάζονται απευθείας από τη Microsoft μέσα στον browser.

---

## Εγκατάσταση (μία φορά, ~15 λεπτά)

### Βήμα 1 — Δημοσίευση στο GitHub Pages
1. Στον λογαριασμό GitHub `atheneosinsurance` φτιάξτε νέο repository, π.χ. `anazitiseis`.
2. Ανεβάστε το `index.html`.
3. Settings → Pages → Branch `main`, φάκελος `/ (root)` → Save.
4. Η διεύθυνση θα είναι: `https://atheneosinsurance.github.io/anazitiseis/`

### Βήμα 2 — Εγγραφή εφαρμογής στο Microsoft Entra
Με τον λογαριασμό διαχειριστή (atheneos@atheneos.onmicrosoft.com) στο https://entra.microsoft.com :

1. **Applications → App registrations → New registration**
   - Name: `ATHENEOS Αναζητήσεις Outlook`
   - Supported account types: **Accounts in this organizational directory only (Single tenant)**
   - Redirect URI: πλατφόρμα **Single-page application (SPA)**, τιμή `https://atheneosinsurance.github.io/anazitiseis/` (ακριβώς, με την κάθετο στο τέλος)
   - Register
2. Από τη σελίδα **Overview** αντιγράψτε:
   - **Application (client) ID**
   - **Directory (tenant) ID**
3. **API permissions → Add a permission → Microsoft Graph → Delegated permissions**: προσθέστε `Mail.Read` (το `User.Read` υπάρχει ήδη).
4. Πατήστε **Grant admin consent for ATHENEOS** → Yes. (Έτσι οι υπάλληλοι δεν θα βλέπουν ερώτηση συναίνεσης.)

### Βήμα 3 — Συμπλήρωση στο index.html
Στην αρχή του κώδικα (αναζητήστε `APP_CONFIG`) βάλτε τα δύο ID:

```js
const APP_CONFIG = {
  clientId: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  tenantId: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
};
```

Ανεβάστε ξανά το αρχείο στο GitHub. Τέλος.

---

## Πρώτη ρύθμιση ομάδων (από εσάς, μία φορά)
1. Ανοίξτε την εφαρμογή → **Ρυθμίσεις ομάδων**.
2. **Ασφαλιστικές**: ελέγξτε/συμπληρώστε τα domains (τα προσυμπληρωμένα είναι ενδεικτικά — επιβεβαιώστε τα με πραγματικά email που λαμβάνετε).
3. **Συνεργάτες**: προσθέστε τα email ή τα domains των συνεργατών.
4. Προσθέστε όσες νέες ομάδες θέλετε (π.χ. «Τράπεζες», «Πραγματογνώμονες»).
5. **Εξαγωγή ρυθμίσεων** → στείλτε το αρχείο `.json` στους συναδέλφους· εκείνοι κάνουν **Εισαγωγή ρυθμίσεων** και έχουν τα ίδια.

## Τι να ξέρετε
- «Απάντηση» = μήνυμα μέσα στην ίδια συνομιλία. Αν κάποιος απάντησε με καινούργιο email, δεν αναγνωρίζεται.
- Αυτόματες απαντήσεις (εκτός γραφείου), ανεπίδοτα και αποδεικτικά ανάγνωσης δεν μετρούν ως απάντηση.
- Όσα email έχουν διαγραφεί ή είναι στην Ανεπιθύμητη αλληλογραφία δεν εμφανίζονται στο «Δεν έχω απαντήσει».
- Κοινόχρηστα γραμματοκιβώτια (π.χ. motor@) δεν ελέγχονται σε αυτή την έκδοση.
- Δεν απαιτείται κλειδί που λήγει (δεν χρησιμοποιείται client secret).
