In de bouwfase heb ik geprobeerd om verloop overlay toe te voegen aan een afbeelding (mugshots)
Onderstaand staat de code beschreven die niet voor het visueel resultaat heeft gezorgd. De acties die ik heb uitgevoerd binnen het bouwen staan hieronder omschrijven: 

**Optie 1:**
De index.html .div. .id. weergeven met de waarde "oval". Het oval element zorgt ervoor dat alle afbeeldingen van squat C worden weergegeven. 

`<!-- Dit is het sterrenstelsel --`
			`<div id="ovals" class="ovals"`


In het css element heb ik linear-gardient toegevoegd, de onderstaande code zorgde ervoor dat de gardient overlag niet werd weergegeven op de afbeeldingen, maar in het midden van de carousel weergaf. 

``.oval {
  `linear-gradient(to bottom, rgba(245, 246, 252, 0.52), rgba(117, 19, 93, 0.73)),`
  `margin: 5em auto;`
  `width: 100%;`
  `height: 100%;`
  `display: flex;`
  `justify-content: center;`
  `align-items: center;`
}
``


**Optie 2:**

