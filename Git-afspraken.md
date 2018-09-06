### Gitflow Workflow
Wij als team hebben besloten om gebruik te maken van de Gitflow Workflow model. Je maakt gebruik van 2 long running branches namelijk; (1) Master en (2) Development. Dit zijn de master en development branch. Alle feature branches die aangemaakt worden komen direct uit de development branch. Wanneer de klant tevreden is met de code op de development branch wordt de development branch gepushed naar de master. Op deze manier weten we dat de master branch altijd in een goede staat is en kunnen we deze branch bijvoorbeeld automatisch laten uploaden voor demos.

Voor een bug maken we een ticket aan met een analyse, vervolgens zal de person die deze ticket krijgt een branch aanmaken voor deze bug. Als de bug is opgelost zal hij met goedkeuring weer worden gemerged met de master. Hotfixes worden behandeld al een snelle commit op de master, hier is geen branch voor nodig, dit is alleen uitsluitend bedoeld voor typfouten of andere kleine foutjes die geen extreme invloed hebben op de applicatie.


### Waarom Gitflow?
Wij gebruiken de Gitflow Workflow omdat wij graag een definitieve en stabiele branch willen hebben waarbij de klant altijd gebruik van kan maken. Iedereen kan aan zijn of haar stukje code werken zonder dat je daarmee andere lastigvalt. We gebruiken een development branch om naar een duidelijk doel te werken namelijk per sprint merchen met de master branch mits goedkeuring van de klant. We hebben een extra controle op de masterbranch, zo filter je foute of onleesbare code eruit. Je houdt je product schoon en andere controleren anderen. Door bij elke sprint oplevering in overleg te gaan met de klant, bepaalt hij/zij uiteindelijk wat er wel niet in het eindproduct komt.

### Git regels 
* `feature-<naam>` en naam verwijst naar de feature waar je aan gaat werken.
* Als je klaar bent met je feature doe je een pull-request op de development branch.
* Na elke sprint voegen we development samen met de master branch, mist goedkeuring van de klant.
* Vermeld je issue id het commit bericht. https://help.github.com/articles/closing-issues-using-keywords/
* Minimaal 2 teamleden moet een pull-request controleren. Als beide akkoord gaan kan het gemerged worden met de desbetreffende branch.
* Los eerst je merge conflicten op voordat je een pull-request doet.
