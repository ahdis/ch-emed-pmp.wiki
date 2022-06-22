# Pharmaceutical Advice document

## Modifying an existing medication

### CHANGE
* CH EMED UC: works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/174988092-c5fe6bed-d5cd-43bf-964f-5d005f14748c.png)
   * [1-1-MTP-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html): 0.5-0-0-0
   * [1-x-PADV-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-PharmaceuticalAdvice-ChangeDosage.json.html): 1-0-0-0

### REFUSE

### CANCEL
* CH EMED UC: works, see [Medication Cards](https://user-images.githubusercontent.com/32767151/174990454-366d4934-e3d3-4355-b8bc-5d4021b02dff.png)
   * [1-1-MTP-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-1-1-MedicationTreatmentPlan.json.html)
   * [2-2-PADV-Triatec](http://build.fhir.org/ig/hl7ch/ch-emed/Bundle-2-2-PharmaceuticalAdvice.json.html): stopp medication


## Adding a comment on an existing medication

### COMMENT
* CH EMED PMP UC
   * [1-1-MTP-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-1-1-MTPDafalgan.json.html)
   * [2-2-PADV-Dafalgan](http://build.fhir.org/ig/ahdis/ch-emed-pmp/Bundle-2-2-PADVDafalgan.json.html): la patiente n’a pas pris le médicament car pas nécessaire, le Voltarène émulgel a fait son effet

