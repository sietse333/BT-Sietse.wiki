## Schetsen:

![wireflow1bt](https://user-images.githubusercontent.com/43068118/162172887-2cbb16c3-62ff-404d-a4a7-78269114facd.jpg)

![20220407_112548](https://user-images.githubusercontent.com/43068118/162172905-a954e99e-4054-4771-82f9-fdea92268045.jpg)

## Progressive enhancement
Progressive enhancement zorgt ervoor dat je een website altijd kan gebruiken maakt niet uit wat er gebeurt. Het is een website opbouwen uit verschillende lagen. Eerst starten met een sterke html kern. Wanneer alle core functionaliteiten goed werken voeg je de css laag toe. Dit zorgt ervoor dat de website er goed en duidelijk uitziet zodat de gebruiker direct weet waar hij/zij moet zoeken. Daarna voeg je Javascript toe voor extra functionaliteiten zoals animaties en interactieve elementen zodat de pagina nog fijner is te gebruiken. Dit zorgt voor een sterke en stabiele website. Al heeft een gebruiker bijvoorbeeld javascript of css uitstaan zal de pagina nog steeds bruikbaar zijn.

Wat enhancements die ik heb toegevoegd in de javascript zijn:
- Validity checker voor de form.
- Local storage zodat als de gebruiker de pagina reset er nog wat informatie staat.

## De lagen in actie:

### html ###
Alle core functionaliteiten werken. Het formulier is duidelijk en de gebruiker kan het invullen.

### css ###
Het is nu gestyled en een stuk meer gebruikers vriendelijk. Er zit verduidelijking waar je in het formulier bezig ben door focus states.

### js ###
De volledige experience. Het maakt gebruik van local storage en extra validation. Hier heb ik ook feature detection op toegepast al wordt het niet ondersteund op oudere browsers

## Testverslag:

### Getest op: safari modern en oud, revolution, Chrome, Samsung internet en Firefox

gradients werken niet op hele oude safari (3.1 3.2) dus ik moest een andere background gebruiken if not supported. Ook werkt required niet op oude safari browsers (3.1 4.0) dus heb ik een stukje javascript validatie geschreven die een waarschuwing stuurt als je een vakje niet hebt ingevuld. 

Ik heb ook gekozen om geen flexbox te gaan gebruiken want oude versies van opera en IE ondersteunen dit niet. Grid wordt door vrijwel alle oude browsers niet ondersteund. Aangezien dit een redelijk simpele pagina is om een form in te vullen heb ik gebruikt gemaakt van margin: auto om alles netjes te centreren. 

Ik maak gebruik van outlines om te laten zien op welk element je bent gefocust. Maar outline is op oude IE en opera mini niet ondersteund. De rede dat ik outline over borders gebruik is omdat borders je pagina laat verspringen. Doormiddel van @supports los ik dit op.

Op oude safari werkt required niet voor form validation. Hiervoor heb ik een stukje javascript geschreven die checkt of alle forms zijn ingevuld. Zo niet krijg je een bericht dat zegt dat je alle vakjes moet invullen. 

Op die oude toestellen is het scherm heel klein dus daar heb ik mijn form op moeten aanpassen. Het probleem was dat de font veel te groot was voor kleinere schermen.

De legend in een fieldset wordt niet gecentreerd in een firefox browser doormiddel van text-align: center. Dus heb ik er margin: auto op gezet zodat het op alle browsers er netjes uitziet.


