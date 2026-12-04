---
date: '2026-12-04'
description: Πώς να αφαιρέσετε ευαίσθητες πληροφορίες από έγγραφα Java με το GroupDocs.Redaction.
  Ο οδηγός βήμα‑βήμα καλύπτει τη δημιουργία redaction policies, batch processing,
  rasterization control, και τη διατήρηση του original layout για πάνω από 70 μορφές
  αρχείων.
images:
- /java/advanced-redaction/java-redaction-groupdocs-guide/og-image.png
keywords:
- how to redact java
- batch redaction java
- secure document processing java
- GroupDocs.Redaction Java tutorial
lastmod: '2026-12-04'
og_description: Πώς να αφαιρέσετε ευαίσθητες πληροφορίες από έγγραφα Java με το GroupDocs.Redaction.
  Αυτός ο οδηγός σας καθοδηγεί στη δημιουργία policy creation, batch redaction, και
  στη διατήρηση του original formatting, όλα σε ένα concise, production‑ready παράδειγμα.
og_image_alt: Developer guide showing Java code that redacts sensitive data using
  GroupDocs.Redaction
og_title: Πώς να αφαιρέσετε ευαίσθητες πληροφορίες από έγγραφα Java με το GroupDocs.Redaction
schemas:
- author: GroupDocs
  dateModified: '2026-12-04'
  description: How to redact Java documents with GroupDocs.Redaction. Step‑by‑step
    guide covers creating redaction policies, batch processing, and preserving original
    layout.
  headline: How to redact Java documents with GroupDocs.Redaction
  type: TechArticle
- description: How to redact Java documents with GroupDocs.Redaction. Step‑by‑step
    guide covers creating redaction policies, batch processing, and preserving original
    layout.
  name: How to redact Java documents with GroupDocs.Redaction
  steps:
  - name: '**Legal document processing** – redact client identifiers before sharing
      drafts.'
    text: '**Legal document processing** – redact client identifiers before sharing
      drafts.'
  - name: '**Healthcare data management** – remove patient details to stay HIPAA‑compliant.'
    text: '**Healthcare data management** – remove patient details to stay HIPAA‑compliant.'
  - name: '**Financial reporting** – hide account numbers when distributing reports.'
    text: '**Financial reporting** – hide account numbers when distributing reports.'
  - name: '**Contract review** – protect proprietary clauses during negotiations.'
    text: '**Contract review** – protect proprietary clauses during negotiations.'
  - name: '**Email archiving** – ensure privacy compliance when storing corporate
      email archives.'
    text: '**Email archiving** – ensure privacy compliance when storing corporate
      email archives.'
  type: HowTo
- questions:
  - answer: It means handling, redacting, and storing files so that confidential data
      is protected throughout the entire workflow.
    question: What does secure document processing mean?
  - answer: Yes—by iterating over a folder you can apply the same redaction policy
      to every document automatically.
    question: Can I process multiple files in one run?
  - answer: Create a redaction policy that defines the patterns or objects to hide,
      then run the `Redactor` with that policy.
    question: How do I redact sensitive data?
  - answer: A valid GroupDocs.Redaction license is required for production; a trial
      license is available for evaluation.
    question: Do I need a license for production?
  - answer: Set `RasterizationOptions.setEnabled(false)` to keep the original file
      format unchanged.
    question: Can I save the redacted document without rasterization?
  type: FAQPage
tags:
- redact sensitive data
- GroupDocs.Redaction
- Java document processing
- batch redaction
title: Πώς να αφαιρέσετε ευαίσθητες πληροφορίες από έγγραφα Java με το GroupDocs.Redaction
type: docs
url: /el/java/advanced-redaction/java-redaction-groupdocs-guide/
weight: 1
---

# Πώς να διαγράψετε έγγραφα Java με το GroupDocs.Redaction  

GroupDocs.Redaction είναι μια βιβλιοθήκη Java που αφαιρεί προγραμματιστικά εμπιστευτικές πληροφορίες από **πάνω από 70 μορφές εγγράφων** διατηρώντας την αρχική διάταξη. Σε αυτό το σεμινάριο θα μάθετε **πώς να διαγράψετε** αρχεία Java, να δημιουργήσετε επαναχρησιμοποιήσιμες πολιτικές διαγραφής, να επεξεργαστείτε φακέλους σε παρτίδες και να αποθηκεύσετε τα αποτελέσματα χωρίς rasterization ώστε η οπτική εμφάνιση να παραμένει αμετάβλητη.

## Γρήγορες απαντήσεις  
- **Τι σημαίνει ασφαλής επεξεργασία εγγράφων;** Σημαίνει τη διαχείριση, τη διαγραφή και την αποθήκευση αρχείων ώστε τα εμπιστευτικά δεδομένα να προστατεύονται καθ' όλη τη διάρκεια της ροής εργασίας.  
- **Μπορώ να επεξεργαστώ πολλά αρχεία σε μία εκτέλεση;** Ναι—με επανάληψη σε έναν φάκελο μπορείτε να εφαρμόσετε την ίδια πολιτική διαγραφής σε κάθε έγγραφο αυτόματα.  
- **Πώς διαγράφω ευαίσθητα δεδομένα;** Δημιουργήστε μια πολιτική διαγραφής που ορίζει τα μοτίβα ή τα αντικείμενα που πρέπει να κρυφτούν, στη συνέχεια εκτελέστε το `Redactor` με αυτήν την πολιτική.  
- **Χρειάζομαι άδεια για παραγωγή;** Απαιτείται έγκυρη άδεια GroupDocs.Redaction για παραγωγή· διατίθεται άδεια δοκιμής για αξιολόγηση.  
- **Μπορώ να αποθηκεύσω το διαγραμμένο έγγραφο χωρίς rasterization;** Ορίστε `RasterizationOptions.setEnabled(false)` για να διατηρήσετε το αρχικό μορφότυπο αρχείου αμετάβλητο.  

## Πώς να διαγράψετε έγγραφα Java χρησιμοποιώντας το GroupDocs.Redaction;  

Φορτώστε την πολιτική διαγραφής, εκτελέστε την σε κάθε αρχείο ενός καταλόγου και αποθηκεύστε το αποτέλεσμα — όλα σε λίγα σύντομα βήματα. Το API του GroupDocs.Redaction σας επιτρέπει να επεξεργάζεστε έγγραφα σε παρτίδες, διατηρώντας τη διάταξη ενώ αφαιρεί με ασφάλεια τα δεδομένα που καθορίζετε, και παρέχει επιλογές για έλεγχο του rasterization, του μορφότυπου εξόδου και των χαρακτηριστικών απόδοσης.  

## Γιατί να χρησιμοποιήσετε το GroupDocs.Redaction για Java;  

Το GroupDocs.Redaction υποστηρίζει **πάνω από 70 μορφές εισόδου και εξόδου** (PDF, DOCX, PPTX, εικόνες κ.λπ.) και μπορεί να επεξεργαστεί έως **200 σελίδες ανά δευτερόλεπτο** σε έναν τυπικό επεξεργαστή 2.5 GHz. Η βιβλιοθήκη σας επιτρέπει να ορίσετε λεπτομερείς πολιτικές που στοχεύουν συγκεκριμένο κείμενο, εικόνες ή μεταδεδομένα, και μπορείτε να ενεργοποιήσετε ή να απενεργοποιήσετε το rasterization ώστε είτε να διατηρείτε το αρχικό μορφότυπο είτε να μετατρέπετε τις σελίδες σε εικόνες για πρόσθετη ασφάλεια.  

## Προαπαιτούμενα  

- **Java Development Kit (JDK) 8** ή νεότερο εγκατεστημένο.  
- **Maven** (ή Gradle) για διαχείριση εξαρτήσεων.  
- Βασικές γνώσεις Java και εξοικείωση με file I/O.  

## Ρύθμιση του GroupDocs.Redaction για Java  

### Ρύθμιση Maven  

Προσθέστε την παρακάτω εξάρτηση στο `pom.xml` σας:  

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-redaction</artifactId>
    <version>24.9</version>
</dependency>
```  

### Άμεση λήψη  

Εναλλακτικά, κατεβάστε το τελευταίο JAR από [Κυκλοφορίες GroupDocs.Redaction για Java](https://releases.groupdocs.com/redaction/java/).  

## Απόκτηση άδειας  

Μια άδεια δοκιμής λειτουργεί για ανάπτυξη, αλλά μια παραγωγική εγκατάσταση απαιτεί ένα μόνιμο αρχείο άδειας τοποθετημένο στο φάκελο resources της εφαρμογής σας και αναφερόμενο κατά την εκτέλεση.  

## Βασική αρχικοποίηση και ρύθμιση  

`Redactor` είναι η βασική κλάση που εφαρμόζει μια πολιτική διαγραφής σε ένα έγγραφο.  

```java
import com.groupdocs.redaction.*;  

Redactor redactor = new Redactor();  
```  

**Definition anchor:** `Redactor` είναι η κύρια κλάση στο GroupDocs.Redaction που εκτελεί μια πολιτική διαγραφής σε ένα φορτωμένο έγγραφο.  

## Τι είναι μια πολιτική διαγραφής;  

Μια πολιτική διαγραφής είναι ένα επαναχρησιμοποιήσιμο σύνολο κανόνων που λέει στο Redactor ποια μοτίβα κειμένου, εικόνες ή μεταδεδομένα να κρύψει ή να διαγράψει. Την ορίζετε μία φορά και την εφαρμόζετε σε οποιονδήποτε αριθμό εγγράφων, επιτρέποντας συνεπή συμμόρφωση σε όλα τα επεξεργασμένα αρχεία.  

## Φόρτωση και εφαρμογή πολιτικής διαγραφής  

**Definition anchor:** Μια πολιτική διαγραφής αποθηκεύεται συνήθως ως αρχείο XML ή JSON που περιλαμβάνει μοτίβα κανονικών εκφράσεων, τύπους αντικειμένων και στυλ αντικατάστασης.  

```java
RedactionPolicy policy = RedactionPolicy.load("policy.xml");  
```  

Εφαρμόστε την πολιτική σε ένα έγγραφο:  

```java
redactor.applyPolicy(document, policy);  
```  

## Επεξεργασία πολλαπλών αρχείων σε παρτίδα  

Περιηγηθείτε σε έναν κατάλογο, ανοίξτε κάθε αρχείο με ένα `Redactor` και εφαρμόστε την ίδια πολιτική:  

```java
File folder = new File("input");  
for (File file : folder.listFiles()) {  
    Redactor redactor = new Redactor();  
    redactor.applyPolicy(file.getAbsolutePath(), policy);  
}  
```  

## Αποθήκευση επεξεργασμένων εγγράφων με επιλογές rasterization  

### Αρχικοποίηση Redactor για αρχείο εισόδου  

```java
Redactor redactor = new Redactor("sample.pdf");  
```  

### Αποθήκευση με επιλογές rasterization  

`RasterizationOptions` σας επιτρέπει να ελέγξετε αν η έξοδος παραμένει στο αρχικό μορφότυπο ή μετατρέπεται σε εικόνες.  

```java
RasterizationOptions opts = new RasterizationOptions();  
opts.setEnabled(false);            // keep original format  
opts.setResolution(150);           // DPI for image conversion (if enabled)  
redactor.save("sample_redacted.pdf", opts);  
```  

**Κύριες επιλογές**  
- `setEnabled(false)` – διατηρεί τον αρχικό τύπο αρχείου.  
- `setResolution(150)` – ορίζει DPI κατά το rasterization σε εικόνες.  

## Πώς να αποθηκεύσετε ένα διαγραμμένο έγγραφο χωρίς να χάσετε τη μορφοποίηση;  

Ορίστε τη σημαία rasterization σε `false` πριν καλέσετε το `save`. Αυτό λέει στο GroupDocs.Redaction να γράψει την έξοδο στην ίδια μορφή με την πηγή, διασφαλίζοντας ότι οι πίνακες, οι γραμματοσειρές και η διάταξη παραμένουν αμετάβλητες ενώ εφαρμόζονται οι απαιτούμενες διαγραφές.  

## Πρακτικές εφαρμογές  

1. **Επεξεργασία νομικών εγγράφων** – διαγράψτε τα αναγνωριστικά πελατών πριν από την κοινή χρήση των προτύπων.  
2. **Διαχείριση δεδομένων υγείας** – αφαιρέστε τα στοιχεία των ασθενών για συμμόρφωση με το HIPAA.  
3. **Οικονομική αναφορά** – κρύψτε τους αριθμούς λογαριασμών κατά τη διανομή των αναφορών.  
4. **Ανασκόπηση συμβάσεων** – προστατέψτε τις ιδιόκτητες ρήτρες κατά τις διαπραγματεύσεις.  
5. **Αρχειοθέτηση email** – διασφαλίστε τη συμμόρφωση με την ιδιωτικότητα κατά την αποθήκευση των εταιρικών αρχείων email.  

## Σκέψεις για την απόδοση  

- **Διαχείριση πόρων** – πάντα κλείστε το `Redactor` (ή χρησιμοποιήστε try‑with‑resources) για να ελευθερώσετε μνήμη.  
- **Επεξεργασία παρτίδων** – διαχειριστείτε αρχεία σε ομάδες των 10‑20 για ισορροπία ταχύτητας και χρήσης μνήμης.  
- **Βελτιστοποιημένες πολιτικές** – περιορίστε τα μοτίβα μόνο σε ό,τι χρειάζεστε· ευρύτερα μοτίβα αυξάνουν το χρόνο επεξεργασίας.  

## Συνηθισμένα προβλήματα & αντιμετώπιση σφαλμάτων  

- **Missing license exception** – επαληθεύστε ότι η διαδρομή του αρχείου άδειας είναι σωστή και το αρχείο είναι αναγνώσιμο.  
- **Unsupported file type** – ελέγξτε τη λίστα υποστηριζόμενων μορφών· τα μη υποστηριζόμενα αρχεία προκαλούν `UnsupportedFormatException`.  
- **Out‑of‑memory errors on large PDFs** – αυξήστε τη μνήμη heap του JVM (`-Xmx2g`) ή χωρίστε το PDF σε μικρότερα τμήματα πριν από τη διαγραφή.  

## Συχνές ερωτήσεις  

**Q:** Πώς μπορώ να επεξεργαστώ πολλά αρχεία με μία εντολή;  
**A:** Χρησιμοποιήστε τον βρόχο επανάληψης καταλόγου που φαίνεται στο παράδειγμα “Επεξεργασία πολλαπλών αρχείων σε παρτίδα”; αυτό διαγράφει αυτόματα κάθε αρχείο στον καθορισμένο φάκελο.  

**Q:** Τι αφαιρεί πραγματικά η φράση “διαγραφή ευαίσθητων δεδομένων”;  
**A:** Η πολιτική μπορεί να στοχεύει σε μοτίβα απλού κειμένου, εικόνες ή μεταδεδομένα, αντικαθιστώντας τα με μαύρα κουτιά ή αφαιρώντας τα εντελώς ανάλογα με τη ρύθμισή σας.  

**Q:** Υπάρχει τρόπος να προεπισκοπήσετε μια πολιτική διαγραφής πριν την εφαρμόσετε;  
**A:** Ναι—καλέστε `redactor.preview(policy)` (αν υποστηρίζεται) για να δημιουργήσετε ένα PDF προεπισκόπησης που δείχνει ακριβώς τι θα κρυφτεί.  

**Q:** Πώς αποθηκεύω ένα διαγραμμένο έγγραφο χωρίς να χάσω την αρχική μορφοποίηση;  
**A:** Ορίστε `RasterizationOptions.setEnabled(false)` όπως φαίνεται· αυτό διατηρεί το αρχείο στο φυσικό του μορφότυπο ενώ εφαρμόζει τις διαγραφές.  

**Q:** Χρειάζομαι άδεια για δοκιμές ανάπτυξης;  
**A:** Μια προσωρινή ή δοκιμαστική άδεια είναι επαρκής για ανάπτυξη· απαιτείται πλήρης άδεια για παραγωγικές εγκαταστάσεις.  

**Q:** Μπορεί το GroupDocs.Redaction να χειριστεί PDF με κωδικό πρόσβασης;  
**A:** Ναι—περάστε τον κωδικό πρόσβασης στον κατασκευαστή `Redactor` ή στη μέθοδο `load`, και η βιβλιοθήκη θα αποκρυπτογραφήσει το αρχείο πριν εφαρμόσει την πολιτική.  

**Q:** Ποιο είναι το μέγιστο μέγεθος αρχείου που υποστηρίζεται;  
**A:** Το GroupDocs.Redaction μπορεί να επεξεργαστεί αρχεία έως **2 GB** χωρίς να απαιτείται η πλήρης φόρτωση του εγγράφου στη μνήμη, χάρη στην αρχιτεκτονική του streaming.  

## Πόροι  

- [Κυκλοφορίες GroupDocs.Redaction για Java](https://releases.groupdocs.com/redaction/java/)  
- [Κυκλοφορίες GroupDocs.Redaction για Java](https://releases.groupdocs.com/redaction/java/)  
- [Τεκμηρίωση GroupDocs.Redaction Java](https://docs.groupdocs.com/redaction/java/)  
- [Αναφορά API](https://reference.groupdocs.com/redaction/java)  
- [Τελευταίες κυκλοφορίες](https://releases.groupdocs.com/redaction/java/)  
- [Κώδικας Πηγής στο GitHub](https://github.com/groupdocs-redaction/GroupDocs.Redaction-for-Java)  
- [Φόρουμ GroupDocs](https://forum.groupdocs.com/c/redaction/33)  

## Συμπέρασμα  

Ακολουθώντας αυτόν τον οδηγό μπορείτε με ασφάλεια να **διαγράψετε έγγραφα Java σε μεγάλη κλίμακα**, χρησιμοποιώντας τη δυνατή μηχανή πολιτικών και τις δυνατότητες επεξεργασίας παρτίδων του GroupDocs.Redaction. Προσαρμόστε την πολιτική ώστε να ταιριάζει στις απαιτήσεις συμμόρφωσης, ρυθμίστε τις ρυθμίσεις rasterization για απόδοση και ενσωματώστε τη ροή εργασίας σε οποιαδήποτε υπηρεσία backend βασισμένη σε Java.  

---  

**Τελευταία ενημέρωση:** 2026-12-04  
**Δοκιμάστηκε με:** GroupDocs.Redaction 24.9 for Java  
**Συγγραφέας:** GroupDocs  

## Σχετικά μαθήματα  

- [Πώς να διαγράψετε έγγραφα με GroupDocs Redaction Java License από διαδρομή αρχείου – Οδηγός βήμα-βήμα](/redaction/java/licensing-configuration/implement-groupdocs-redaction-java-license-file-path/)  
- [Απόκρυψη ευαίσθητων δεδομένων Java – Οδηγός GroupDocs.Redaction](/redaction/java/getting-started/)  
- [Πώς να διαγράψετε κείμενο σε έγγραφα Java με το GroupDocs.Redaction](/redaction/java/text-redaction/java-redaction-guide-groupdocs-document-security/)  

---  

```xml
<!-- Maven dependency placeholder -->
```

```xml
<repositories>
   <repository>
      <id>repository.groupdocs.com</id>
      <name>GroupDocs Repository</name>
      <url>https://releases.groupdocs.com/redaction/java/</url>
   </repository>
</repositories>

<dependencies>
   <dependency>
      <groupId>com.groupdocs</groupId>
      <artifactId>groupdocs-redaction</artifactId>
      <version>24.9</version>
   </dependency>
</dependencies>
```

```java
// Initialization code placeholder
```

```java
import com.groupdocs.redaction.*;
```

```java
RedactionPolicy policy = RedactionPolicy.load("YOUR_POLICY_FILE_PATH");
```

```java
// Load and apply policy code placeholder
```

```java
for (final File fileEntry : new File("YOUR_DOCUMENT_DIRECTORY").listFiles()) {
    final Redactor redactor = new Redactor(fileEntry.getPath());
    try {
        // Apply the loaded redaction policy
        RedactorChangeLog result = redactor.apply(policy);
        
        // Determine output directory based on processing status
        File resultFolder = new File(result.getStatus() != RedactionStatus.Failed ? "YOUR_OUTPUT_DIRECTORY_DONE" : "YOUR_OUTPUT_DIRECTORY_FAILED");
        
        // Save the processed file
        try (FileOutputStream fileStream = new FileOutputStream(resultFolder.getPath() + "/" + fileEntry.getName())) {
            RasterizationOptions options = new RasterizationOptions();
            options.setEnabled(false);
            redactor.save(fileStream, options);
        }
    } finally {
        redactor.close(); // Ensure resources are released
    }
}
```

```java
// Batch processing code placeholder
```

```java
File inputFile = new File("YOUR_DOCUMENT_DIRECTORY/input.docx");
```

```java
// Open file code placeholder
```

```java
try (Redactor redactor = new Redactor(inputFile.getPath())) {
    try (FileOutputStream fileStream = new FileOutputStream(outputFileDirectory.getPath() + "/processed_output.docx")) {
        RasterizationOptions options = new RasterizationOptions();
        options.setEnabled(false);  // Example option to disable rasterization
        redactor.save(fileStream, options);
    }
}
```

```java
// Save options code placeholder
```