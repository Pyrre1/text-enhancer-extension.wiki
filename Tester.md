# Testspecifikation

**System:** Text Enhancer Extension  
**Version:** 1.0.1  
**Datum:** 2025-11-06  
**Testmiljö:**  
- OS: Windows 11  
- Webbläsare: Chrome
- Testverktyg: Manuell testning

## Testfall

| Testfall | Referens | Beskrivning |
|---------|----------|-------------|
| KR1     | Konvertera text | Kontrollera att textstorlek kan ökas och minskas |
| KR2     | Fontändring | Kontrollera att fonten byts |
| KR3     | Färgändring | Kontrollera att färgändring fungerar för valda kategorier |
| KR4     | Återställning | Kontrollera att återställning återställer till ursprungligt läge |
| KR5     | Highlight | Kontrollera att highlight fungerar och synkroniseras med UI |




# Testrapport 1

**Datum:** 2025-11-06  
**Systemversion:** 1.0.1   
**Testmiljö:**  
- OS: Windows 11  
- Webbläsare: Chrome
- Testverktyg: Manuell testning

## Testfall och resultat

| Testfall | Referens | Status | Kommentar |
|---------|----------|--------|-----------|
| Konvertera text | KR1 | Pass | Textstorlek ändrades korrekt. | 
|Fontändring| KR2 | Pass |Fonten ändras enligt förväntad cykel. |
| Färgändring | KR3 | Pass | Färgändring fungerade för valda kategorier. |
| Återställning | KR4 | Pass/Fail | Återställning fungerar som förväntat så länge menyn inte stängs mellan. |
| Highlight | KR5 | Pass/Fail | Fungerar som förväntat tills menyn stängs då risk för osync uppstår. |

## Sammanfattning

Alla testfall kördes enligt testplanen.  
3 testfall passerade utan problem, 2 testfall misslyckades i hälften av testerna, men lyckades i andra.  
Återställning och highlight behöver förbättras för att uppnå full funktionalitet.

## Testresultat - dokumentation
### KR1: Storleksförändring
Före:
<img width="994" height="160" alt="Skärmbild 2025-11-06 105257" src="https://github.com/user-attachments/assets/a16aeaa9-8cbf-472f-92b9-d5e487eb11df" />

Efter:
<img width="1002" height="205" alt="Skärmbild 2025-11-06 105847" src="https://github.com/user-attachments/assets/43b69071-f9b5-46c0-85f7-f9fbea9cae79" />

___________
### KR2: Fontförändring
Före:
<img width="983" height="199" alt="Skärmbild 2025-11-06 110214" src="https://github.com/user-attachments/assets/f23e360e-d371-4ce3-a836-e9a0c534c83c" />

Efter:
<img width="951" height="197" alt="Skärmbild 2025-11-06 110228" src="https://github.com/user-attachments/assets/0d21d383-db1e-48bc-9fb4-441f0a01dd33" />

_________
### KR3: Färgförändring.
Val:
<img width="262" height="78" alt="Skärmbild 2025-11-06 110039" src="https://github.com/user-attachments/assets/32edae44-493c-4b23-9a73-eede5e3c9e38" />

Resultat:
<img width="978" height="196" alt="Skärmbild 2025-11-06 105937" src="https://github.com/user-attachments/assets/95ba04b2-e815-41c0-af0d-8d7e01c75b28" />

Val 2:
<img width="284" height="82" alt="Skärmbild 2025-11-06 110025" src="https://github.com/user-attachments/assets/6dd6b32a-e46e-49c3-9524-f5593ead3ec5" />

Resutlat 2:
<img width="987" height="197" alt="Skärmbild 2025-11-06 105921" src="https://github.com/user-attachments/assets/eb01119d-b5df-4145-aea5-56940fea385a" />

Eget val: 
<img width="262" height="48" alt="Skärmbild 2025-11-06 110130" src="https://github.com/user-attachments/assets/b2c023e3-9291-4e5d-b22d-44b3ca1d0aa2" />
 
Resultat:
<img width="981" height="199" alt="Skärmbild 2025-11-06 110144" src="https://github.com/user-attachments/assets/15adb529-135f-4070-85f9-b7fd716367a3" />

_____
### KR4: Återställning (utan att lämna meny)  
Före:
<img width="947" height="194" alt="Skärmbild 2025-11-06 111939" src="https://github.com/user-attachments/assets/211298ce-4627-4c28-9016-be3612d84e2d" />

Efter:
<img width="962" height="153" alt="Skärmbild 2025-11-06 110319" src="https://github.com/user-attachments/assets/244dc857-8499-4449-9e2d-daa11a8d5ec5" />

___________
### KR5 Highlight Knapp och element (utan att lämna meny)  
Omarkerat:

Knappar:
<img width="267" height="61" alt="Skärmbild 2025-11-06 110508" src="https://github.com/user-attachments/assets/3ace6bcb-2acb-4120-bc5d-f7371ec05035" />
Text:
<img width="948" height="151" alt="Skärmbild 2025-11-06 110500" src="https://github.com/user-attachments/assets/414504ba-5ed7-4b13-97b4-7e8f11df60d0" />

Markerat:

Knappar:
<img width="263" height="59" alt="Skärmbild 2025-11-06 110452" src="https://github.com/user-attachments/assets/0cd18609-1c74-4499-b71a-dac6b920e3eb" />
Text:
<img width="962" height="153" alt="Skärmbild 2025-11-06 110319" src="https://github.com/user-attachments/assets/e4ec4bf3-3ae1-4819-82a8-1bb299a05b72" />

