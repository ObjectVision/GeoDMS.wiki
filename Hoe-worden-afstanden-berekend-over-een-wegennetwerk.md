## maak een verbonden netwerk

Om afstanden te berekenen over een netwerk, moet dit verbonden zijn. Met
verbonden wordt bedoeld dat herkomst (vaak woningen) en
bestemmingslocaties (vaak voorzieningen) via een link aan een
wegennetwerk verbonden zijn.

De eerste stap in het berekenen van afstanden is daarom dat de herkomst
en bestemmingslocaties worden gekoppeld met het bestaande wegennetwerk,
geïllustreerd door het volgende voorbeeld.

*figuur 1: woonlokaties, voorzieningen, wegen en water*

In figuur 1 geven de zwarte huisjes de locaties van woningen aan. De
voorzieningen worden gerepresenteerd door rode vlaggetjes. De zwarte lijnen
tonen de wegsegmenten.

Voor iedere woning en voorziening wordt een verbinding gemaakt naar het
dichtstbijzijnde wegsegment, resulterend in de volgende figuur (zie de
[[connect]] functie):

*figuur 2: verbonden netwerk van woningen, voorzieningen en
wegsegmenten*

## bereken afstanden over een verbonden netwerk

Met dit verbonden netwerk kunnen afstanden worden berekend van ieder
punt naar ieder ander punt.

Afstanden worden berekend door de som van de afstanden van af te leggen
segmenten bij elkaar op te tellen, zie de volgende figuur:

*figuur 3: af te leggen segmenten voor de kortste route van bestemming A
naar voorziening B.*

De afstand van A naar B wordt berekend door de som van het aantal meters
te nemen van de af te leggen vijf wegsegmenten (zie de
[[Impedance obsolete Dijkstra]] functies)