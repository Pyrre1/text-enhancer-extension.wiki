# Kravspecifikation — Text Enhancer Extension

## Översikt
Denna kravspecifikation beskriver de funktionella krav som gäller för Text Enhancer Extension. Målet är att ge användaren möjlighet att manipulera text på webbsidor genom att ändra storlek, font och färg.

## Kravlista

| ID   | Namn             | Typ         | Prioritet | Testfall         | Beskrivning |
|------|------------------|-------------|-----------|------------------|-------------|
| KR1  | Ändra textstorlek| Funktionellt| Hög       | [Test1]        | Användaren ska kunna öka och minska textstorlek |
| KR2  | Ändra font       | Funktionellt| Medel     | [Test2]        | Användaren ska kunna byta font på vald text |
| KR3  | Ändra färg       | Funktionellt| Hög       | [Test3]        | Användaren ska kunna ändra textfärg |
| KR4  | Återställning    | Funktionellt| Hög       | [Test4]        | Användaren ska kunna återställa text till ursprungligt skick |
| KR5  | Highlight        | Funktionellt| Medel     | [Test5]        | Pluginet ska visuellt visa vilka element som är med i den aktiva selektionen |

## KR1: Ändra textstorlek
Som användare med nedsatt syn eller andra funktionsvariationer vill jag kunna justera textstorleken utan att behöva zooma in eller ut på sidan.

**Delkrav:**
- Öka textstorlek stegvis
- Minska textstorlek stegvis
- Sätta till ett min/max-värde
- Återställ till standardstorlek

**Testfall:**
- [Test1] Välj textkategori, klicka “Öka storlek” — verifiera att texten blir större. (Resultatet ska vara att texten ändras enligt användarens val.)

## KR2: Ändra font
Som användare vill jag kunna byta font för att anpassa utseendet och underlätta läsandet.

**Delkrav:**
- Byt font till nästa i cykeln (serif, sanserif, ursprungsfonten)
- Återställ font

**Testfall:**
- [Test2] Välj textkategori, klicka “Byt font” — verifiera att fonten ändras

## KR3: Ändra färg
Som användare vill jag kunna byta färg, både text och textbakgrund för att anpassa utseendet och underlätta läsandet.

**Delkrav:**
- Byt färg efter förvalda settings
- Kunna välja färg på text och/eller bakgrund efter eget önskemål
- Återställ färg

**Testfall:**
- [Test3] Välj textkategori, klicka på förvalsknappar, eller egenvals-rutorna — verifiera att färgen ändras

## KR4: Återställa
Som användare vill jag kunna återställa en eller samtliga förändringar jag lagt till.

**Delkrav:**
- Återställa en sak i taget
- Återställa allt till ursprung

**Testfall:**
- [Test4] Väl i en vald textkategori, klicka “Återställ X” eller "Återställ allt" — verifiera att X eller samtliga förändringar återställs.

## KR5: Highlight
Som användare vill jag få en visuell återkoppling om vilka textelement som är aktiva och kommer påverkas.

**Delkrav:**
- Visuell återkoppling i form av highlight av valda element.
- Avmarkering om element tas bort.

**Testfall:**
- [Test5] Välj textkategori, se i browsern vilka element som är tillagda.
