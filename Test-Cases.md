In order to test different cases described in the use cases of the implementation guides [CH EMED PMP](http://build.fhir.org/ig/ahdis/ch-emed-pmp/usecase-french.html) and [CH EMED](http://build.fhir.org/ig/hl7ch/ch-emed/usecase-french.html), the following test cases shall be performed.

**Test environment:**   
* Using CARA PMP with Mobile Access Gateway and Matchbox: https://test.ahdis.ch/mag-pmp2/#/mag   
  (Settings -> MAG = https://test.ahdis.ch/mag-pmp2/fhir/)
* Patients: 
   * MAGMED010 (Loris Bertrand PALOLA, 1995-05-23), MPI-ID: 68e0258d-20c6-4f6c-8740-00e9e0f0d29f
   * MAGMED011 (Trong Sang NEFF-WINGEIER, 1987-10-08), MPI-ID: e7963774-9098-445f-9cab-5d52234b52c3
* Note: Do NOT delete this document: NEFF-WINGEIER-appc.xml - text/xml - urn:ihe:iti:appc:2016:consent


## 1. Adding a medication

### 1.1 MTP: Different dosages
* 1.1.1 CH EMED PMP - UC 1: [MTP Voltaren](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-2-MTPVoltaren.json.html) with **structured dosage normal (1-1-1-1)**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage: Matin/Midi/Soir/Nuit = 1 dose
* 1.1.2 CH EMED PMP - UC 2: [MTP Hydrocortison](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2i-MTPHydrocortisone.json.html) with **structured dosage split (0.5-0-1-0)**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage: Matin = 0.5 comprimé & Soir = 1 comprimé
* 1.1.3 CH EMED PMP - UC 1: [MTP Similasan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-3-MTPSimilasan.json.html) with **unstructured dosage (special dosage)**
   * 'Provide and Register'*
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage text: *"Prendre 10 gouttes le soir ..."*

### 1.2 MTP: Start-/end dates
* 1.2.1 CH EMED PMP - UC 1: MTP Voltaren with **start and end date** (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for both dates in MedicationStatement.dosage.timing.repeat.boundsPeriod.start/end
* 1.2.2 CH EMED PMP - UC 2: [MTP Aspirin](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2c-MTPAspirin.json.html) with **unknown end date**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for start date in MedicationStatement.dosage.timing.repeat.boundsPeriod.start (no end date!)
* 1.2.3 CH EMED PMP - UC 1: [MTP Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html) with **no explicit defined start/end date**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for date in MedicationStatement.informationSource.extension:ch-ext-epr-time (no start/end date in MedicationStatement.dosage.timing.repeat.boundsPeriod)

### 1.3 MTP: Reason
* 1.3.1 CH EMED PMP - UC 1: MTP Similasan (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Raison du traitement: insomnies"*

### 1.4 MTP: Patient instructions 
* 1.4.1 CH EMED PMP - UC 2: MTP Hydrocortison (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Instructions de médication: bei einem Juckreizanfall"*

### 1.5 MTP: Route of administration
* 1.5.1 CH EMED PMP - UC 2: MTP Hydrocortison (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Voie et localisation: Voie orale"*

### 1.6 MTP: Reserve medication
* 1.6.1 CH EMED PMP - UC 1: MTP Dafalgan with **dosage structured normal** (document same as above)
   * 'Provide and Register' 
   * 'Medication Card' & 'Transform To FHIR'
      * Check MedicationStatement.dosage for element: `"asNeededBoolean": true`
* 1.6.2 CH EMED PMP - UC 2: MTP Hydrocortison with **dosage structured split** (document same as above)
   * 'Provide and Register' 
   * 'Medication Card' & 'Transform To FHIR'
      * Check both MedicationStatement.dosage for element: `"asNeededBoolean": true`
* 1.6.3 CH EMED PMP - UC 1: [MTP Dermed](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-3-MTPDermed.json.html) with **dosage unstructured**
   * Add manually the element `"asNeededBoolean": true` to MedicationStatement.dosage
      * IG: The element or path you referenced does not exist: dosage[nonstructured].asNeededBoolean
      * 🛑 Issue: [#19](https://github.com/ahdis/ch-emed-pmp/issues/19) allow 'in reserve' in unstructured dosage (-> [CH EMED issue #117](https://github.com/hl7ch/ch-emed/issues/117))
   * 'Medication Card' & 'Transform To FHIR'
      * Check MedicationStatement.dosage for element: `"asNeededBoolean": true`
* 🟡 Note: Reserve medication is not currently provided in the Swiss exchange format, see [CH EMED issue #72](https://github.com/hl7ch/ch-emed/issues/72).

## 2. Modifying an existing medication

### 2.1 PADV: CHANGE
* 2.1.1 CH EMED - UC Step 1-1 and PADV description: **change posology**
   * [1-1-MTP-Triatec](http://fhir.ch/ig/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html): 0.5-0-0-0
   * [1-x-PADV-Triatec](http://fhir.ch/ig/ch-emed/Bundle-PharmaceuticalAdvice-ChangeDosage.json.html): 1-0-0-0
   * compare both Medication Card documents (PDF) and check if the dosage has changed, see [example](https://user-images.githubusercontent.com/32767151/212261831-092eb586-f775-4662-9f40-d83556c080bb.png) (Retested 13.01.2023 :white_check_mark:)
* 2.1.2 CH EMED PMP - UC 1: **change posology**
   * [3-1-MTP-Cetirizine](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-1-MTPCetirizine.json.html): 0-0-1-0 
   * [3-2-PADV-Cetirizine](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-2-PADVCetirizine.json.html): 1-0-1-0 
   * compare both Medication Card documents (PDF) and check if the dosage has changed, see [example](https://user-images.githubusercontent.com/32767151/175040613-617a225b-6ac3-4889-959c-244e57e93c25.png) (Retested 08.02.2023 :white_check_mark:)
* 2.1.3 CH EMED PMP - UC 3: Change in the **future** due to wrong posology
   * [MTP PASPERTIN 7d](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3d-MTPPaspertin.json.html): 0-0-0-1
   * [PADV PASPERTIN 7d (CHANGE)](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3e-PADVPaspertin.json.html): 1-0-0-0
   * compare both Medication Card documents (PDF) and check if the dosage has changed (1 dose Nuit -> 1 dose Matin)

### 2.2 PADV: CANCEL
* 2.2.1 CH EMED - UC Step 1-1 and 2-2: **stopp medication**
   * [1-1-MTP-Triatec](http://fhir.ch/ig/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html)
   * [2-2-PADV-Triatec](http://fhir.ch/ig/ch-emed/Bundle-2-2-PharmaceuticalAdvice.json.html): stopped 
   * compare both Medication Card documents (PDF) and check if the medication has stopped, see [example](https://user-images.githubusercontent.com/32767151/174990454-366d4934-e3d3-4355-b8bc-5d4021b02dff.png) (Retested 19.01.2023 :white_check_mark:)
* 2.2.2 CH EMED PMP - UC 1: **stopp medication**
   * [1-3-MTP-Temesta](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-3-MTPTemesta.json.html)
   * [2-1-PADV-Temesta](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-1-PADVTemesta.json.html): stopped
   * compare both Medication Card documents (PDF) and check if the medication has stopped, see [example](https://user-images.githubusercontent.com/32767151/185153294-cf5e0afc-5694-45ae-8b4b-81845aea34cf.png) (Retested 17.02.2023 :white_check_mark:)
   * search in the Medication List document (FHIR) for the comment: "selon téléphone avec le médecin, arrêter le traitement car inefficace" (Retested 17.02.2023 :white_check_mark:)
* 2.2.3 CH EMED PMP - UC 3: Change in the **future** due to wrong duration
   * [MTP SINTROM 7d](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3a-MTPSintrom.json.html): 7 days
   * [PADV SINTROM 7d (CANCEL)](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3b-PADVSintrom.json.html): stopp due wrong duration
   * [MTP SINTROM 10d](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3c-MTPSintrom.json.html): new with 10 days
   * 🛑 Issue: [#16](https://github.com/ahdis/ch-emed-pmp/issues/16) unstructured dosage: start/end date

## 3. Adding a comment on an existing medication

### 3.1 PADV: COMMENT
* 3.1.1 CH EMED PMP - UC 1
   * [1-1-MTP-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html) (Dr Rochat)
   * [2-2-PADV-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-2-PADVDafalgan.json.html) (Pharmacien Pharm): la patiente n’a pas pris le médicament car pas nécessaire, le Voltarène émulgel a fait son effet
   * compare both Medication Card documents (PDF) and check if the author of the medical decision has changed and the comment is added, see [example](https://user-images.githubusercontent.com/32767151/185157182-a466e5e3-964b-4f04-aa2a-b334308068ea.png) (Retested 17.02.2023 :white_check_mark:)





