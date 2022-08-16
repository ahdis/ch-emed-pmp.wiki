Testing of the use cases specified in the Implementation Guides [CH EMED PMP](http://build.fhir.org/ig/ahdis/ch-emed-pmp/usecase-french.html) and [CH EMED](http://build.fhir.org/ig/hl7ch/ch-emed/usecase-french.html) is described below.

**Test environment:**   
* Using CARA PMP with Mobile Access Gateway and Matchbox: https://test.ahdis.ch/matchbox/#/mag
* Patient: MAGMED011 (Trong Sang NEFF-WINGEIER, 1987-10-08), MPI-ID: e7963774-9098-445f-9cab-5d52234b52c3
* HCP: Login with HIN 

**Test protocol:**   
Use Case | Adding a medication (MTP) | Modifying an existing medication (PADV) | Medication Card document
--- | --- | --- | --- 
x | x | x | x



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

## Adding a comment on an existing medication

### COMMENT
* CH EMED PMP UC
   * [1-1-MTP-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html) (Dr Rochat)
   * [2-2-PADV-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-2-PADVDafalgan.json.html) (Pharmacien Pharm): la patiente n’a pas pris le médicament car pas nécessaire, le Voltarène émulgel a fait son effet
   * works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/175043499-fba467e0-54b0-4ec8-b3a5-f01249182485.png)


