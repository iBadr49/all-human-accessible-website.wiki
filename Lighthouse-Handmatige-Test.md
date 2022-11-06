# Analyse 
## Lighthouse test

<img src="https://user-images.githubusercontent.com/112857932/199212984-5e905538-7b42-47c9-b757-2d34747d7d3d.png" >

***

Zoals je op het foto ziet mijn accessibility resultaat is 95%, dat komt door de witte achtergrond en de turquoise kleur, deze twee kleuren worden zo gebruikt op de huidige ViniMini website.

# Handmatige test
## Keyboard

Nou ik denkt dat mijn website een duidelijk tab-volgorde heeft, hij slaat de navbar over want ik heb ze nog niet als button gemaakt ze zijn gewoon een (li) zonder links dus dat is logisch. <br>
Wat nog misschien beter kan! Ik heb een (ChatBox) gemaakt hij werkt nog niet maar de tab gaat alleen naar de (invoer-balk) maar niet naar de (SEND) Button dat wordt geskipt tijdens het tabben, ik weet nog niet waarom maar ja dat vind ik beetje vreemd. 

## Screenreader
Het was wel duidelijk wat de screen reader aan het lezen was, ik denk wel dat de navbar beter kan want de screen reader ging bij elke li.item ging (list item zeggen voor dat hij de list item gaat noemen) en dat heeft hij gedaan bij 2 van mijn pagina's en 1 niet, bij die pagina begint hij gelijk alle nav list item te noemen. Misschien dat kan ik nog verbeteren dan is het duidelijk hoeveel en wat voor List.items er zijn.

## Interactieve elements
De interactieve elementen op de website (linkjes, knoppen en buttons) zijn wel goed te onderscheiden met een normaal tekst. linkjes en buttons hebben allemaal een hover-effect, zo is het makkelijk te onderscheiden.

## Heading en landmarks
Ik zie nu dat mijn website niet helemaal lekker is opgebouwd volgens de HTML hierarchy, ik heb 2x H1 gebruikt en van h2 naar h4 gesprongen!! Dat ga ik nog aanpassen.

## Kleur Contrast
<img src="https://user-images.githubusercontent.com/112857932/199224620-df4a2d78-e224-495b-bb08-8232aab527e7.png" width="30%">
<img src="https://user-images.githubusercontent.com/112857932/199224798-c453ce04-82bf-4994-a14e-3186fa594dba.png" width="30%">


***
De kleurcontrast van je website is heel belangrijk voor de toegankelijkheid, ik heb een test gedaan en boven zie je de resultaat. <br>
Nou de 1st is niet goed, ik kon wel een de achtergrond veranderen zoals de origineel vinimini website misschien zou dat een oplossing zijn. En de 2de is wel goed.

# Bouwen

Ik heb een chat onderaan mijn proces pagina gemaakt, dat heb ik met html/css en een stukje Js gemaakt. <br>
Hier stukje Html code: <br>

```
    </div>
    <button class="open-button" onclick="openForm()">Chat</button>
    <div class="chat-popup" id="myForm">
      <form action="/action_page.php" class="form-container">
        <h3>Chat</h3>
        <label for="msg"><b>Groep</b></label>
        <textarea placeholder="Type message.." name="msg" required></textarea>
        <button type="submit" class="btn">Send</button>
        <button type="button" class="btn cancel" onclick="closeForm()">Close</button>
      </form>
    </div>

```

### Resultaat

![image](https://user-images.githubusercontent.com/112857932/200172030-3e5d919a-8c65-403e-b1de-504a6e8e600c.png)


# Ontwerpen

Ik heb wat kleine changes gemaakt in mijn pagina's, eigenlijk ik heb niet veel veranderd in mijn 2de versie, het enige wat ik kon doen is een Chat en mijn website responsive maken. Dus nu is hij wel toegankelijk.


# Integreren

Mijn website of resultaat kan je op mijn Github Page makkelijk vinden.

# Testen

Dat heeft eigenlijk mijn Opdracht gever gedaan tijdens het review afgelopen vrijdag, ik heb wat feedback gekregen, belangrijkste feedback was van koop hij zei "Progressive discloser"! Betekenis gaan jullie zien in mijn 3de VERSIE. 


# Conclusie
Met een Accessibility van 95% en uit de handmatige test kan en de feedback die ik tijdens de review heb gekregen, moet er nog heel veel verbeterd worden aan mijn vinimini website. Zoals de screenreader om door de pagina te kunnen tabben kan beter, de hiërarchie klopt niet, kleur contrast kan nog beter etc. 


 

 
