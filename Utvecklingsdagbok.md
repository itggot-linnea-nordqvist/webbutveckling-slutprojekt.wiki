**Vad var jag stoltast över?**
Jag tror jag fick med det mesta vi lärt oss(?).
Är även nöjd med att jag skrev såpass mycket som jag gjorde i min utvecklings-dagbok om man jämför med tidigare gånger. Det var lite dåligt i början av slutprojektet men sen gick det bättre. 

**Vad var svårast?**
Det svåraste var att inte få den att se likadan ut som alla andra projekt jag gjort och försöka utmana mig själv lite. Vet inte om det gick så vidare bra egentligen. Javascripten blev inte så himla snygg heller men jaja, det är ju inte det som testas. 

**Vilka förbättringar skulle jag göra med obegränsat med tid?**
Jag hade försökt göra den mer anpassbar för olika storlekar av de två enheterna. 

Angående mina skisser. Det blev en hel del ändringar, många för att jag inte tyckte de skulle testa de saker vi lärt oss utan skulle endast kräva att jag skulle behöva lära mig nya saker, ofta javascript. Vissa följde jag ganska så bra med i till exempel desktop versionerna hade jag glömt att lägga till en meny under headern (gjorde dock nya skisser innan desktop), vilket jag egentligen tänkt från början att göra.  

### 2019-05-12

**Vad gjorde jag idag?**
* Jag lade in en font-family på min profil-sida, samt redigerade och lade in en profilbild där med (en för mobil, en för desktop. Jag lade även in en img.
* Jag gjorde en yttre och inre-layout i mitt sms-dokument. Till desktop versionen satte jag dit två stycken reklam-boxar som jag i mobilversionen satte width till 0 för att de inte skulle synas. 
* Gjorde den sida som var tänkt till meny till home-page istället och skissade en ny meny. I menyn så satte jag list-style-type till none för att få bort prickarna framför. Satte att länkarna skulle display:block för att jag då skulle kunna hantera dem som vanliga box-element. Satte padding på den och även text-align center för att centrera texten i rutan. Använde hover för att göra rutans bakgrundsfärg lite mörkare när man höll musen över. Jag gjorde även valet här att göra nav till en meny som glider in från sidan med hambugarmenyn och göra den jag tänkt till menyn i skisserna till en egen html-sida. Satte även menyn under headern för desktop eftersom den skulle vara synlig. Eftersom den inte låg i wrappern kunde jag inte använda grid-template-area utan fick sätta ett grid-gap där jag kunde lägga menyn efter att ha satt position:absolute och top till den höjd som headern var. 
* Gjorde allt mer desktop-anpassat med media-queries. Gjorde några små-ändringar som till exempel att justera visibility eller margin på element. Ibland ändrade jag grid-template-area. Innan jag gjorde den desktop anpassad gjorde jag nya skisser eftersom vissa av mina var lite för simpla. 
* Jag snyggade till i DOM-träden lite så att det lättare gick att se vad som var vad.
* Optimerade min kod lite, går säkert att optimera mycket mer men lyckades ändå ta bort ett 30-tal onödiga rader. 
* Sorterade även upp dem i min CSS. Vet inte om det var nödvändigt men det störde mig lite att allt låg huller om buller. 

**Vad hade jag problem med?**
* När jag satte border runt mina element på min sms html-dokument så blev det dubbelt då de låg ovanpå varandra. Löste detta genom att endast sätta border-style på toppen och till vänster med border-top/left-style: solid. Satte då även border där nere på sista lådan med nth-child. 
* Jag ville att alla mina länkar skulle vara jämt fördelade i min meny på desktopversionen eftersom de ligger horisontellt. Problemet var att i nav(menyn) så låg även en ikon som jag bara satt visibility:hidden på för att den inte skulle synas i desktop. Jag löste detta genom att sätta position:absolute på ul-listan och göra bredden till 100% för att den då skulle gå över ikonen. När jag gjort detta kunde jag med flex använda justify-content:space-evenly utan problem.

### 2019-05-11

**Vad gjorde jag idag?**
* Jag redigerade alla profilbilderna i photoshop och lade in dem. Jag använde lagermask för att redigera och satte även några filter på vissa. Gjorde två versioner av alla, en för desktop och en för mobil. Mobilversionen anpassade jag storleken efter den största mobil-versionen så den skulle passa alla. 
* Jag gjorde min quiz-sidan. Inget jätte komplicerat. Satte en reklam-ruta längst ner och satte position fixed på den så den alltid skulle hänga med när man scrollade som de brukar göra. Länkade även två andra sidor som bekräftade om man svarat rätt eller fel. 
* Gjorde layouten till min profil-html sida med grid-template-area eftersom det var det enklaste och smidigaste alternativet. Gjorde en informations-box som länkar till informationen på samma dokument genom att sätta id på alla element jag ville länka till. Använde nth-child(2n) för att sätta en större margin på varannan punkt i listan. Bestämde mig för att strunta i det elementet i mina skisser där det endast stod att man behövde betala för att låsa upp. Kände att det inte skulle visa allt som jag ville visa och lade därför till flera element efter varandra istället. 

**Vad hade jag problem med?**
* När jag skulle sätta länkarna till om man svarat rätt eller fel ville jag att man skulle kunna klicka på hela boxen och inte bara på texten inuti för att komma dit. Jag löste detta genom att sätta länken inuti box-elementet men sedan sätta display:block på länken och göra höjden och bredden till 100% av the parent vilket då var boxen. 
* Mitt photoshop program krånglade lite och den vita färgen jag använde när jag skulle använda layers och lagermask blev svart av någon anledning. Installerade om alla grundinställningarna för att lösa det, tog dock alldeles för mycket tid att lösa det. 
* Visste inte hur jag skulle placera mina edit-element vid sidan av de andra i profil-html sida. Kom fram till att position absolute var det bästa alternativet. Problemet var att den förhöll sig till body vilket blev helt fel. Satte position:relative på de element som de skulle förhålla sig till och problemet löste sig. 

**Nästa gång ska jag...**
* Lägga in en roligare font till några av sidorna och även lägga in en profil-bild som är till användaren. 
* Ska fixa SMS-sidan
* Ska fixa menyn samt göra allt desktop-anpassat. 

### 2019-05-09

**Vad gjorde jag idag?**
* Idag fixade jag klart min like sida.
* Jag gjorde funktioner i javascript som till exempel lägger på ett element på profilen om man trycker tummen upp/tummen ner. Trycker man tummen upp läggs det till ett element som täcker hela profilen (la det i profil-elementet och satte width och height till 100%) och den får då en grön bakgrundsfärg. Jag satte opacity:n till 0,7 så man fortfarande ska se igenom. Samma fast med röd färg om man trycker tummen ner för att visa på att man dislike:at. 
* Satte z-index på dem så den första hamnade längst fram och så vidare. 
* Satte in mina ikoner, lade in två stycken element i boxen längst ner i profilerna och satte in mina ikoner där. Satte border-radius till 50% för att göra dem runda och satte sedan en border på dem för att få en cirkel runt mina ikoner. Centrerade dessa med display:flex och justify-content: center; align-items: center;. Dock så ville jag att mina ikoner skulle vara jämnt fördelade på min box längst ner i profilen så satte justify-content till display evenly istället. 
* Satte in informationstexten i info-elementet. 

**Vad hade jag problem med?**
* Jag satte en transition på mitt profil-element eftersom dessa ska åka åt vänster och försvinna ur syn när man trycker på dem för att visa dem under. Problemet var att jag inte fick min transition att fungera. Detta var på grund av att jag inte satt left till något i själva profil-elementet utan bara sagt att när man trycker på en av "knapparna" så ska left vara -100vw. När jag satte left till något löste sig transition problemet. 
* Detta gav dock upphov till ett nytt problem. Satte jag left till ett specefikt pixel antal blev den inte centrerad oavsett hur brev skärmen var som jag ville. Använde jag auto blev den centrerad men då fungerade inte transition igen. Jag fixade detta genom att sätta left till 50% och sedan använda transform: translate (-50%); vilket innebär att den flyttar något 50% till vänster vilket innebär att den tillsammans med left: 50% centrerar elementet. 

**Nästa gång ska jag...**
* Photoshoppa och lägga in profil-bilderna. 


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
