> Ik wil een enquête kunnen invullen over de minor Web Development, met verschillende antwoordmogelijkheden. Ik wil duidelijk zien waar ik ben en hoeveel ik nog te doen heb. Ik wil eerder ingevulde vragen kunnen herzien. Als ik de enquête niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven.

## Vereisten voor de Enquete

- Studentgegevens (naam + nummer) verplicht **INPUT** (Pattern bij studentnr toevoegen met RegEx)

START Enquete

- Per vak 

	- naam **INPUT**
	- docent(en) **INPUT** 
	- weken waarin je het vak deed **INPUT**
<br>////////////////////////////////////////////////////////////////////////
	- beoordeling op schaal 1-10 van **DROPDOWN**
	- lesstof (hoe moeilijk is het) **DROPDOWN**
	- uitleg (hoe duidelijk is het uitgelegd) **DROPDOWN**
<br>///////////////////////////////////////////////////////////////////////
	- eigen inzicht (hoe goed snap je het) **INPUT**
	- Zorg ervoor dat de gebruiker niet teveel formuliervelden in 1 keer ziet.

	
- Validatie: Zorg ervoor dat het formulier compleet wordt ingevuld. Geef duidelijke foutmeldingen. Bedenk zelf wanneer en hoe de validatie zal plaatsvinden. **Gebruik required | Zorg er voor dat de gebruiker niet de enquete kan finishen**
- Als ik de enquete niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven. **Opslaan in Local storage**
- Duidelijke interface waarmee gebruiker terug kan naar vorige vragen. (En misschien ook om een vraag over te slaan?)
- Duidelijke interface die aangeeft waar je bent in het formulier **3/9 Progress** 
- Je mag geen zichtbare radio buttons gebruiken (Radio groups) **Zover ik weet gebruik ik deze niet**
- Het formulier moet een light mode en dark mode hebben. **Light / Dark mode**

## User story keuze onderbouwing
Ik heb gekozen om de eindopdracht enquete invullen te maken omdat, ik denk dat ik hier veel van kan leren. Zelf heb ik nog niet zo super veel met forms en alles gewerkt dus lijkt dit me een leuke uitdaging. Ook lijkt me een mooie opdracht om Progressive Enhancement op toe te passen. Ik denk dat alle andere opdrachten meer interactieve visuele elementen verisen om de functionaliteiten van die apps te ondersteunen. Ik ben lerende maar ben nog lang niet een expert in webdevelopment. Hierom wil ik een realistisch doel opzetten voor me zelf en daarom heb ik gekozen voor deze user story.

## Schetsen
Ik heb twee eerste schetsen gemaakt om een beetje een globaal beeld te schetsen van hoe het design er uit komt te zien. Zoals te zien valt worden er buttons gebruikt om naar voren en naar achter in het proces te bewegen. Hierdoor kan de gebruiker ook eventjes een stap overslaan.
![23c7ddf6-b39f-42b2-b822-2f4ce80adc28](https://user-images.githubusercontent.com/76910947/227334919-80677df9-5138-4b26-be46-0ffd7f274489.jpg)

## Error validation
Met de volgende manier kunnen we client side wanneer een input invalid ingevuld wordt een error message displayen. 
```
input:invalid ~ element {
visibility: visible;
}
```

