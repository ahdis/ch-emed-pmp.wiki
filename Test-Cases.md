In order to test different cases described in the use cases of the implementation guides [CH EMED PMP](http://build.fhir.org/ig/ahdis/ch-emed-pmp/usecase-french.html) and [CH EMED](http://build.fhir.org/ig/hl7ch/ch-emed/usecase-french.html), the following test cases shall be performed.

**Test environment:**   
* Using CARA PMP with Mobile Access Gateway and Matchbox: https://test.ahdis.ch/matchbox/#/mag
* Patient: MAGMED011 (Trong Sang NEFF-WINGEIER, 1987-10-08), MPI-ID: e7963774-9098-445f-9cab-5d52234b52c3
* Note: Do NOT delete this document: NEFF-WINGEIER-appc.xml - text/xml - urn:ihe:iti:appc:2016:consent


## Adding a medication

### Different dosages
* CH EMED PMP - UC 1: [MTP Voltaren](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-2-MTPVoltaren.json.html) with **structured dosage normal (1-1-1-1)**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage: Matin/Midi/Soir/Nuit = 1 dose
* CH EMED PMP - UC 2: [MTP Hydrocortison](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2i-MTPHydrocortisone.json.html) with **structured dosage split (0.5-0-1-0)**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage: Matin = 0.5 comprimé & Soir = 1 comprimé
* CH EMED PMP - UC 1: [MTP Similasan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-3-MTPSimilasan.json.html) with **unstructured dosage (special dosage)**
   * 'Provide and Register'*
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the dosage text: *"Prendre 10 gouttes le soir ..."*

### Start-/end dates
* CH EMED PMP - UC 1: MTP Voltaren with **start and end date** (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for both dates in MedicationStatement.dosage.timing.repeat.boundsPeriod.start/end
* CH EMED PMP - UC 2: [MTP Aspirin](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2c-MTPAspirin.json.html) with **unknown end date**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for start date in MedicationStatement.dosage.timing.repeat.boundsPeriod.start (no end date!)
* CH EMED PMP - UC 1: [MTP Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html) with **no explicit defined start/end date**
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR'
      * Check for date in MedicationStatement.informationSource.extension:ch-ext-epr-time (no start/end date in MedicationStatement.dosage.timing.repeat.boundsPeriod)

### Reason
* CH EMED PMP - UC 1: MTP Similasan (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Raison du traitement: insomnies"*

### Patient instructions 
* CH EMED PMP - UC 2: MTP Hydrocortison (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Instructions de médication: bei einem Juckreizanfall"*

### Route of administration
* CH EMED PMP - UC 2: MTP Hydrocortison (document same as above)
   * 'Provide and Register'
   * 'Medication Card' & 'Transform To FHIR' & 'Pdf'
      * Check for the *"Voie et localisation: Voie orale"*

### Reserve medication
* 🟡 Reserve medication is not currently provided in the Swiss exchange format, see [CH EMED issue #72](https://github.com/hl7ch/ch-emed/issues/72).
* CH EMED PMP - UC 1: MTP Dafalgan with **dosage structured normal** (document same as above)
   * 'Provide and Register' 
   * 'Medication Card' & 'Transform To FHIR'
      * Check MedicationStatement.dosage for element: `"asNeededBoolean": true`
* CH EMED PMP - UC 2: MTP Hydrocortison with **dosage structured split** (document same as above)
   * 'Provide and Register' 
   * 'Medication Card' & 'Transform To FHIR'
      * Check both MedicationStatement.dosage for element: `"asNeededBoolean": true`
* CH EMED PMP - UC 1: [MTP Dermed](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-3-MTPDermed.json.html) with **dosage unstructured**
   * Add manually the element `"asNeededBoolean": true` to MedicationStatement.dosage
      * IG issue: The element or path you referenced does not exist: dosage[nonstructured].asNeededBoolean
   * 'Medication Card' & 'Transform To FHIR'
      * Check MedicationStatement.dosage for element: `"asNeededBoolean": true`
   * 🛑 Error: `"text": "The document '209f5ae1-e7ef-4912-9a44-473722259efc' is not valid: Schematron error: {[[Text@0x7f0f25ae: content=[(MedicationTreatmentPlanEntryContentModule): choice (hl7:templateId[@root='1.3.6.1.4.1.19376.1.5.3.1.4.7.1']  or  hl7:templateId[@root='1.3.6.1.4.1.19376.1.5.3.1.4.8']  or  hl7:templateId[@root='1.3.6.1.4.1.19376.1.5.3.1.4.9']) does not contain enough elements [min 1x]]]; fpi=null; icon=null; lang=null; see=null; space=null]} in {/hl7:ClinicalDocument/hl7:component/hl7:structuredBody/hl7:component/hl7:section/hl7:entry/hl7:substanceAdministration}."`
   * See also [issue #17](https://github.com/ahdis/ch-emed-pmp/issues/17)


## Modifying an existing medication

### CHANGE
* CH EMED UC
   * [1-1-MTP-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html): 0.5-0-0-0
   * [1-x-PADV-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-PharmaceuticalAdvice-ChangeDosage.json.html): 1-0-0-0
   * works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/174988092-c5fe6bed-d5cd-43bf-964f-5d005f14748c.png)
* CH EMED PMP UC
   * [3-1-MTP-Cetirizine](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-1-MTPCetirizine.json.html): 0-0-1
   * [3-2-PADV-Cetirizine](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-3-2-PADVCetirizine.json.html): 1-0-1
   * works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/175040613-617a225b-6ac3-4889-959c-244e57e93c25.png)
* Change in the **future** due to wrong posology

### REFUSE

### CANCEL
* CH EMED UC
   * [1-1-MTP-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html)
   * [2-2-PADV-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-2-2-PharmaceuticalAdvice.json.html): stopp medication
   * works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/174990454-366d4934-e3d3-4355-b8bc-5d4021b02dff.png)
* CH EMED PMP UC
   * [1-3-MTP-Temesta](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-3-MTPTemesta.json.html)
   * [2-1-PADV-Temesta](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-1-PADVTemesta.json.html): stopp medication
   * works

* Change in the **future **due to wrong duration

## Adding a comment on an existing medication

### COMMENT
* CH EMED PMP UC
   * [1-1-MTP-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html) (Dr Rochat)
   * [2-2-PADV-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-2-PADVDafalgan.json.html) (Pharmacien Pharm): la patiente n’a pas pris le médicament car pas nécessaire, le Voltarène émulgel a fait son effet
   * works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/175043499-fba467e0-54b0-4ec8-b3a5-f01249182485.png)




