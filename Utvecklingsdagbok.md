### 2019-05-08

**Vad gjorde jag idag?**
* Jag lade in mina skisser (gjorde dem i början, bara glömt lägga in dem)
* Jag länkade min like.html sida och började lite smått på den. 
* Jag skapade tre stycken element och sedan inre element i dessa för att använda som informations-box och även där man ska trycka ja eller nej.
* Satte en dotted border runt elementen. 

**Vad hade jag problem med?**
* Jag hade lite svårt med att få dessa att ligga på varandra. Löste det problemet genom att sätta position relative på parent elementet (så de andra elementen skulle förhålla sig till det och inte dokumentet) och sedan position absolute på de inre elementen. Centrerade dem med display flex och satte top på de inre till auto för att centrera. 

**Nästa gång ska jag...**
* sätta in ikoner. 
* sätta in z-index så rätt element hamnar överst. 
* få elementen att åka höger eller vänster beroende på vilken ikon du trycker på. 

### 2019-05-07

**Vad gjorde jag idag?**
* Jag fixade så att mina cirklar har en 1:1 ratio genom att sätta både höjden och bredden på the parent till dem till samma med vw. 
* Centrerade dessa med flex och ändrade så att om man hovrar så kommer margin runt boxen att bli noll och cirkeln kommer bli större. Satte en transition på detta.
* Lade in ikoner från material-icons i alla cirklar och justerade storleken på dessa genom att tillkalla alla element med klassen class="material-icons" som kommer från elementet med id:t id="square".
* Fixade headern. Satte in en animation där. Genom att sätta position:relative och sedan använda @keyframes rör den sig åt höger och tillbaka. Satte så den inte slutar med animation-iteration-count: infinite; 
* Satte in ett nav lite snabbt och kopplade det till javascript. 

**Vad hade jag problem med?**
* Jag hade svårt att centrera cirklarna i mitten av main men löste det genom att lägga den begränsande boxen i en annan box som fick täcka hela main. Kunde sedan använda display: flex för att centrera den. 
* Fastnade även lite på hur jag skulle tillkalla endast vissa element när jag skulle ändra storlek och färg på ikonerna i cirklarna men löste som sagt det med #square .material-icons

**Nästa gång ska jag...**
* göra min "swipe" sida genom att lägga flera element på varandra och sedan använda javascript för att få dem att åka höger eller vänster beroende på vad du trycker och då även visar elementet som låg under. 
* snygga till min meny och lägga en padding på länkarna. Ska även länka ihop de sidor jag börjat på.


### 2019-04-25
Jag började med min yttre layout och gjorde ett grid med grid-template-areas. Lade in en ikon. Försökte göra mina fyra boxar så de fick en 1:1 ratio men det funkade inte riktigt, ska lösa det. Nästa gång ska jag fixa min layout till home sidan samt börja på min andra sida. Vill även lägga in en animation. 

### 2019-04-11
Gjort klart mina skisser. Nästa gång ska jag börja med den yttre layouten till layout-html som ska finnas på varje sida. Ska göra det med stasis. Gjorde även min mappstruktur. 

### 2019-04-04
Idag har jag mest sökt runt och försökt hittat information om vad jag ska göra. Jag beslutade mig för att göra en dejtingsida där ett av kraven är att man ska ha högt IQ. Testet ska vara jättedumt och jag har börjat på mina skisser. Nästa gång ska jag göra klart dem, kanske hemma.
