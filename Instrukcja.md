### MainPage

Aplikacja ma za zadanie ukazać (smutną) prawdę o stanie środowiska, w którym się znajdujesz. Aby to uczynić, zbiera informacje z wielu źródeł, i prezentuje je w zbiorczej postaci. Każdego mogą jednak interesować inne informacje, dlatego należy świadomie wybrać z których źródeł chcemy skorzystać. Można włączyć wszystkie źródła, ale dane będą się pokrywać, a poza tym - odpytanie każdego źródła wymaga czasu (a więc aplikacja działa tym wolniej, im więcej źródeł włączymy; co więcej, niektóre systemy limitują czas pracy aplikacji w tle - a więc może aplikacji nie udać się ściągnąć danych w przydzielonym czasie), poza tym odpytanie serwera oznacza transmisję sieciową (a może mamy limit transferu?), no i zużycie nieraz cennych dżuli energii z akumulatora telefonu. Dlatego przygodę z aplikacją należy zacząć od włączenia źródeł, które nas interesują.

|||
| ---- | ---- |
| [[img/Smog-guide-MainPage.jpg]] | Po uruchomieniu aplikacji powita nas następujący ekran: <ol> <li> porównywanie stanu środowiska ([skok](instrukcja#porownanie), <li> wybór miejsca, dla którego app ma pokazać dane (]skok](instrukcja#menuFav)), <li> przejście do krótkiej informacji o programie, <li> przejście do strony Ustawień ([skok](instrukcja#ustawienia))</ol><br /> Aby skorzystać z aplikacji, należy przy pierwszym uruchomieniu przejść do Ustawień. <br /> Przy kolejnych uruchomieniach app na ekranie mogą pojawić się zapamiętane dane.|

### ustawienia

|||
| ---- | ---- |
| [[img/Smog-guide-Settings.jpg]] | 	Zaprezentowane tutaj ustawienia są wspólne dla Windows oraz Android.<br /><ol> <li> numer wersji aplikacji (widoczne 1912 oznacza grudzień 2019 roku) <li> wybór miejsca, dla którego dane o stanie środowiska wczytywane są podczas uruchamiania aplikacji. Na liście znajdują się pozycje zapisane wedle procedury opisanej [tutaj](instrukcja#menuFav) <li> aplikacja potrafi wyliczyć wilgotność względną w pomieszczeniu, gdybyśmy wymienili całe powietrze w środku na to zza okna. Aby to zrobić, potrzebna jest objętość pomieszczenia... <li> ... oraz docelowa temperatura (do której zewnętrzne powietrze ochłodzimy bądź podgrzejemy) - [zob. tu](instrukcja#details-2) <li> włącznik symulacji GPS, po włączeniu pokazują się pola: <li> szerokość geograficzna, oraz <li> długość geograficzna - wartości te będą wykorzystane zamiast danych z systemu lokalizacji (Galileo, Beidou, GPS, itp.) <li> zapisanie danych, w formie dwu przycisków. Wycofanie się ze strony ustawień bez zapisania zmian spowoduje anulowanie zmian! <li> przejście do ustawień źródeł danych - zanim po raz pierwszy skorzystamy z app, należy tam wejść ([skok](instrukcja#Źródła)) <li> dzielenie się danymi z innymi aplikacjami (tylko Windows) ([skok](instrukcja#sharing) </ol>|
| [[img/Smog-guide-Settings-1.jpg]] | Zaprezentowane tu ustawienia są dostępne jedynie w wersji Windows. W miejscu jasnego paska jest seria ustawień, która była już zaprezentowana przy poprzednim ekranie. <ol><li> opcja historyczna: wybór informacji prezentowanej na głównej flizie programu. Zawartość listy wypełniana jest zgodnie z ostatnio wczytanymi danymi, więc przed użyciem tej opcji konieczne jest pierwsze wczytanie danych. W aktualnej wersji app istnieje [wygodniejszy](instrukcja#menuItem) (i bardziej elastyczny, za to nie działający na XBox) sposób prezentowania bieżącej informacji na ekranie. <li> wybór pomiędzy aktualizacją danych raz na godzinę (ale zgodnie z położeniem GPS), albo raz na pół godziny (zgodnie z ostatnio zapamiętaną pozycją) <li> wybór poziomu alertów - czy aplikacja ma nas powiadamiać o zmianach w środowisku? Szczegóły: [zobacz niżej](instrukcja#sett-alerts). <li>  przełącznik pomiędzy poziomami (limitami) według EU albo WHO (w dużej mierze są one tożsame). <li> włącznik zapisywania historii pomiarów (logu). <li>  otwarcie folderu z zapisaną historią pomiarów. <li> dane po wczytaniu mogą zostać zapamiętane - wtedy po ponownym uruchomieniu aplikacji zobaczymy dane z ostatniego sprawdzenia a nie pusty ekran. </ol>|
| [[img/Smog-guide-sett-alerts.jpg]] | Aplikacja podczas wczytywania danych może nas powiadomić o zmianach w stanie środowiska (zarówno przekroczeniach limitów jak i powrocie do normy). <ol> <li> wyłączenie powiadomień <li> powiadomienia tylko o przekroczeniu przez aktualną wartość dopuszczalnej średniej rocznej (dopuszczalne są najmniejsze wartości). Ale np. dla dwutlenku siarki będzie to średnia dobowa. <li> powiadomienia o przekroczeniu dopuszczalnej średniej godzinowej (dla dwutlenku siarki będzie to średnia ośmiogodzinna). <li> powiadomienia o dwukrotnym przekroczeniu dopuszczalnej średniej godzinowej.</ol> <br />  Wybór trzech wykrzykników oznacza że interesuje nas tylko naprawdę zły stan środowiska, zaś wybór jednego wykrzyknika spowoduje, że dość często będziemy informowani o zmianach (przekroczenie na zmianę z powrotem do czystego powietrza). |

### toasts

|||
| ---- | ---- |
| [[img/Smok-guide-toast1.jpg]] | A tak wygląda powiadomienie od aplikacji: w tym wypadku, poziom tlenków azotu wrócił do normy, za to bardzo dużo jest pyłów PM10 (oba według czujnika GIOS) |

### Źródła

|||
| ---- | ---- |
| [[img/Smog-guide-Src-0.jpg]] | Aplikacja zbiera dane z wielu różnych serwisów, jednak domyślnie są one powyłączane. Należy świadomie włączyć to, co nas interesuje - oszczędzając w ten sposób zarówno akumulator w telefonie, jak i transfer danych.  <p>Zacznijmy od wskazania interesującego nas obszaru - np. wybór "Europa" spowoduje pokazanie tylko tych Źródeł (serwisów), które udostępniają dane dla całej Europy (a nie pokaże Źródeł które potrafią pokazać dane jedynie dla Polski).  <p>W opisie każdego źródła podane jest: <ul><li>informacja o typie danych (pomiarach) jakich możemy z tego źródła oczekiwać, <li>ewentualna uwaga że źródło nie jest sprawdzane podczas pracy w tle (domyślnie: jest), <li>ewentualna uwaga że źródło nie jest wykorzystywane przy porównaniach (domyślnie: jest), <li>przy typie danych (pomiarze) może pojawić się informacja, że pomiar może wygenerować powiadomienia (np. o przekroczeniu norm). </ul> |
| [[img/Smog-guide-Src-1-basic.jpg]] | Większość źródeł prezentowane jest na tej stronie w następującym układzie: <ol> <li>Nazwa źródła (na ekranie głównym może być prezentowana później w wersji skróconej) <li>Link do informacji o źródle (na serwerze źródła) <li>Włączenie/wyłączenie danego źródła | 
</ol> |
| [[img/Smog-guide-Src-2-withAPIkey.jpg]] |  Niektóre źródła wymagają uzyskania tzw. API key. <ol> <li>Pole do wpisania API key <li>Link prowadzący do strony pozwalającej uzyskać taki API key </ol> |
| [[Smog-guide-Src-3-dodatkowe]] | Niektóre źródła, które będą omówione oddzielnie, pozwalają na dokładniejsze konfigurowanie: <ol> <li><a href='https://www.seismicportal.eu'>European-Mediterranean Seismological Centre</a>, źródło nie wykorzystywane przy pracy w tle. <ul> <li>ostatnie trzęsienie ziemi najsilniej odczuwane w danej lokalizacji <li>suma energii trzęsień ziemi nie dalszych niż podana odległość </ul> <li>jak blisko musi być trzęsienie ziemi, żeby je uwzględnić przy sumowaniu, <li>wśród przeliczeń energii trzęsień ziemi, można zobaczyć w ile miesięcy tyle energii zużywamy (wartość w kWh czyli w jednostkach takich jak domowy licznik energii), <li>oraz, ile na miesięcy wszystkie elektrownie kraju można byłoby wyłączyć, gdyby udało się złapać całą energię (należy jednak wpisać roczną produkcję w TWh, bo taką wartość możemy znaleźć w różnych zestawieniach), <li><a href='http://monitor.pogodynka.pl/'>Instytut Meteorologii i Gospodarki Wodnej</a>, dane hydrologiczne (dane dotyczą jedynie Polski). Źródło nie wykorzystywane przy porównaniach. <br/> Czujnik musi znajdować się nie dalej niż 25 km.<br/> Prezentowany jest stan rzek. Zestaw danych zależy od konkretnych czujników, najczęściej będą to: <ul> <li>głębokość rzeki. Używane do powiadamiania (zarówno przy stanach niskich, jak i wysokich). <li>przepływ wody. Używane do powiadamiania (zarówno przy stanach niskich, jak i wysokich). <li>temperatura wody </ul> <li>przełącznik pokazywania albo wszystkich rzek (stacji) w promieniu 25 km, albo tylko najbliższej. <li><a href='http://monitor.pogodynka.pl/'>Instytut Meteorologii i Gospodarki Wodnej</a>, dane meteorologiczne (dane dotyczą jedynie Polski). Źródło nie wykorzystywane przy pracy w tle. <br/> Czujnik musi znajdować się nie dalej niż 10 km.<br/> Zestaw danych zależy od konkretnych czujników, najczęściej będą to: <ul> <li>temperatura <li>prędkość i kierunek wiatru <li>prędkość porywów wiatru <li>suma opadów </ul> <li>przełącznik pokazywania opadu 10 minutowego albo godzinnego. <li>nie zapomnij zapisać zmian! </ol> |


Serwisy według zasięgu:
<ul>
<li>niezależne od wybranej lokalizacji
 <ul>
 <li><a href='https://www.foreca.com/'>Foreca</a>, źródło nie wykorzystywane przy porównaniach ani przy pracy w tle. Dane niezależne od lokalizacji: 	<ul><li>aktualnie najcieplejsze miejsce na świecie <li>aktualnie najzimniejsze miejsce na świecie </ul>
 <li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, pierwszy zestaw danych. Źródło nie wykorzystywane przy porównaniach; dane niezależne od lokalizacji: <ul> <li>K-index, czyli poziom aktywności magnetycznej - używane do powiadamiania.</ul>
<li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, drugi zestaw danych. Źródło nie wykorzystywane przy porównaniach ani przy pracy w tle; dane niezależne od lokalizacji:
	<ul>
		<li>gęstość wiatru słonecznego
		<li>szybkość wiatru słonecznego
		<li>temperatura wiatru słonecznego
	</ul>
 <li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, trzeci zestaw danych. Źródło nie wykorzystywane przy porównaniach; dane niezależne od lokalizacji:
	<ul> <li>ostrzeżenia o burzach magnetycznych, zakłóceniach łączności, itp. - używane do powiadamiania. </ul>
</ul> 

<li>ogólnoświatowe
<ul>
<li><a href='http://radioactiveathome.org'>Radioactive @ Home</a>, źródło nie wykorzystywane przy pracy w tle. Czujnik musi znajdować się nie dalej niż 50 km. <ul> <li>aktualny poziom promieniowania tła. </ul>
<li><a href='https://darksky.net/'>DarkSky</a> (wymaga APIkey): <ul> <li>poziom stężenia ozonu <li>widzialność <li>indeks UV (czyli czy grozi nam poparzenie słoneczne - używane do powiadamiania) <li>zachmurzenie <li>temperatura punktu rosy <li>temperatura odczuwalna <li>oraz ostrzeżenia, typu mgła, gołoledź, etc. - używane do powiadamiania. </ul> |
 <li><a href='https://airly.eu/'>Airly</a> (wymaga API key), źródło głównie europejskie. Czujnik musi znajdować się nie dalej niż 10 km.<br/> Zestaw danych zależy od konkretnych czujników, najczęściej będą to: <ul> <li>wilgotność <li>temperatura <li>stężenie pyłów o cząstkach o średnicy < 1 mikrometra (PM<sub>1</sub>) <li>stężenie pyłów o cząstkach o średnicy < 2.5 mikrometra (PM<sub>2.5</sub>) - taki pył może przedostawać się w płucach do krwi. Jeśli podane jest także stężenie PM<sub>1</sub>, to wtedy PM<sub>2.5</sub> obejmuje tylko pył który nie jest wliczony w PM<sub>1</sub>. Używane do powiadamiania. <li>stężenie pyłów o cząstkach o średnicy < 10 mikrometra (PM<sub>10</sub>). Jeśli podane jest także stężenie PM<sub>2.5</sub>, to wtedy PM<sub>10</sub> obejmuje tylko pył który nie jest wliczony w PM<sub>2.5</sub>. Używane do powiadamiania. </ul> 


<li>europejskie
<ul>
 <li><a href='https://www.eea.europa.eu/'>European Environment Agency</a>, źródło głównie europejskie. Jest to "suma" krajowych sieci czujników, więc dla terenu Polski jest tożsama z danymi GIOŚ.<br/> Czujnik musi znajdować się nie dalej niż 10 km.<br/> Zestaw danych zależy od konkretnych czujników, najczęściej będą to: <ul> <li>stężenie pyłów o cząstkach o średnicy < 2.5 mikrometra (PM<sub>2.5</sub>) - taki pył może przedostawać się w płucach do krwi. Używane do powiadamiania. <li>stężenie pyłów o cząstkach o średnicy < 10 mikrometra (PM<sub>10</sub>). Jeśli podane jest także stężenie PM<sub>2.5</sub>, to wtedy PM<sub>10</sub> obejmuje tylko pył który nie jest wliczony w PM<sub>2.5</sub>. Używane do powiadamiania. <li>stężenie benzenu (C<sub>6</sub>H<sub>6</sub>). Używane do powiadamiania, ale według limitu europejskiego (WHO nie ustaliło swojego limitu). <li>stężenie dwutlenku siarki (SO<sub>2</sub>). Używane do powiadamiania. <li>stężenie tlenków azotu (NO<sub>x</sub>). Używane do powiadamiania. <li>stężenie ozonu (O<sub>3</sub>). Używane do powiadamiania. </ul> 



<li>oraz źródła z danymi dotyczącymi polski







| [[img/Smog-guide-Src-1.jpg]] | Aplikacja zbiera dane z wielu różnych serwisów, jednak domyślnie są one powyłączane. Należy świadomie włączyć to, co nas interesuje - oszczędzając w ten sposób zarówno akumulator w telefonie, jak i transfer danych. <p>W opisie każdego źródła podane jest: <ul><li>informacja o typie danych (pomiarach) jakich możemy z tego źródła oczekiwać, <li>ewentualna uwaga że źródło nie jest sprawdzane podczas pracy w tle (domyślnie: jest), <li>ewentualna uwaga że źródło nie jest wykorzystywane przy porównaniach (domyślnie: jest), <li>przy typie danych (pomiarze) może pojawić się informacja, że pomiar może wygenerować powiadomienia (np. o przekroczeniu norm). </ul> <ol> <li><a href='https://www.foreca.com/'>Foreca</a>, źródło nie wykorzystywane przy porównaniach ani przy pracy w tle. Dane niezależne od lokalizacji: <ul><li>aktualnie najcieplejsze miejsce na świecie <li>aktualnie najzimniejsze miejsce na świecie </ul> <li><a href='https://darksky.net/'>DarkSky</a>: <ul> <li>poziom stężenia ozonu <li>widzialność <li>indeks UV (czyli czy grozi nam poparzenie słoneczne - używane do powiadamiania) <li>zachmurzenie <li>temperatura punktu rosy <li>temperatura odczuwalna <li>oraz ostrzeżenia, typu mgła, gołoledź, etc. - używane do powiadamiania. </ul> <li>aby można było skorzystać z serwisu DarkSky, konieczne jest pobranie "klucza API" i wpisanie go <li>link, po kliknięciu w który przeniesie nas na stronę DarkSky, do generowania klucza. <li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, pierwszy zestaw danych. Źródło nie wykorzystywane przy porównaniach; dane niezależne od lokalizacji: <ul> <li>K-index, czyli poziom aktywności magnetycznej - używane do powiadamiania.</ul> <li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, drugi zestaw danych. Źródło nie wykorzystywane przy porównaniach ani przy pracy w tle; dane niezależne od lokalizacji: <ul> <li>gęstość wiatru słonecznego <li>szybkość wiatru słonecznego <li>temperatura wiatru słonecznego </ul> <li><a href='https://www.noaa.gov/'>National Oceanic and Atmospheric Administration</a>, trzeci zestaw danych. Źródło nie wykorzystywane przy porównaniach; dane niezależne od lokalizacji: <ul> <li>ostrzeżenia o burzach magnetycznych, zakłóceniach łączności, itp. - używane do powiadamiania. </ul> </ol> |
| [[img/Smog-guide-Src-2.jpg]] |   |
| [[img/Smog-guide-Src-3.jpg]] | <ol><li><a href='http://gios.gov.pl/'>Główny Inspektorat Ochrony Środowiska</a>, dane dotyczą jedynie Polski. <br/> Czujnik musi znajdować się nie dalej niż 10 km. <br /> Zestaw danych zależy od konkretnych czujników, najczęściej będą to: <ul> <li>stężenie pyłów o cząstkach o średnicy < 2.5 mikrometra (PM<sub>2.5</sub>) - taki pył może przedostawać się w płucach do krwi. Używane do powiadamiania. <li>stężenie pyłów o cząstkach o średnicy < 10 mikrometra (PM<sub>10</sub>). Jeśli podane jest także stężenie PM<sub>2.5</sub>, to wtedy PM<sub>10</sub> obejmuje tylko pył który nie jest wliczony w PM<sub>2.5</sub>. Używane do powiadamiania. <li>stężenie benzenu. Używane do powiadamiania, ale według limitu europejskiego (WHO nie ustaliło swojego limitu). <li>stężenie dwutlenku siarki. Używane do powiadamiania. <li>stężenie tlenków azotu. Używane do powiadamiania. <li>stężenie ozonu. Używane do powiadamiania. </ul> |

### sharing

|||
| ---- | ---- |
| [[img/Smog-guide-Sharing.jpg]] | Zaprezentowane tu ustawienia są dostępne jedynie w wersji Windows. <ol> <li>zapisywanie danych po ich odczytaniu (tożsame z włącznikiem na stronie Ustawień) <li>zapisywanie danych także w chmurze (OneDrive) <li>udostępnienie danych innym aplikacjom  <li>udostępnienie innym aplikacjom klucza DarkSky (chodzi tu przede wszystkim o inną moją aplikację) <li>zapisanie ustawień </ol>|

### MainPage

|||
| ---- | ---- |
| [[img/Smog-guide-mainPage-menuFav.jpg]] |  Po włączeniu interesujących nas źródeł danych można zażądać pokazania stanu środowiska. Możemy tego dokonać na trzy sposoby:<br/> <ol> <li>przycisk rozwijania menu pokazanego na obrazku, <li>opcja podstawowa: pokaż dane dla aktualnego położenia, <li>wybierz położenie korzystając z mapy (tylko pod Windows; na PC działa znacznie wolniej niż w telefonie), <li>lista zapisanych punktów (ulubionych), <li>możliwość zapisania bieżącego położenia jako ulubionego - opcja jest aktywna dopiero po wczytaniu danych. Po zapisaniu pozycji, możemy ją wybrać jako pozycję startową (strona [Ustawień](instrukcja#ustawienia), poz. 2), a także wykorzystać do porównywania stanu środowiska - zobacz [opis niżej](instrukcja#cmpFav). </ol>|

### mapa

|||
| ---- | ---- |
| [[img/Smog-guide-map.jpg]] | Wybór lokalizacji z mapy - dostępne tylko pod Windows. <ol> <li>Aby wskazać aplikacji żądaną pozycję, należy dłużej na niej przytrzymać palec. </ol>|

### MainPage

|||
| ---- | ---- |
| [[img/Smog-guide-mainPage-loading.jpg]] |   Po wybraniu pozycji, aplikacja zacznie wczytywać dane, pokazując w trakcie dane cząstkowe (lista aktualizowana jest po wczytaniu danych z każdego źródła). <ol> <li>ProgressRing pokazuje, że aplikacja jest w trakcie ściągania danych. |
| [[img/Smog-guide-mainpage-alerts.jpg]] |   Po wczytaniu wszystkich danych, zostaną one przefiltrowane (zostaną tylko dane z najbliższego sensora w danym źródle). Każdy pomiar ma swój wiersz, z następującymi elementami: <ol> <li>nazwa mierzonego parametru <li>zmierzona wartość <li>źródło danych <li>odległość od czujnika <li>czasem pojawi się także oznaczenie przekroczenia norm (jeden, dwa lub trzy wykrzykniki; analogicznie do ustawiania poziomu powiadamiania w [Ustawieniach](instrukcja#ustawienia)). </ol>|
| [[img/Smog-guide-mainpage-menuitem.jpg]] |  Z każdym wierszem związane jest menu kontekstowe: <ol> <li>pokazanie szczegółów (dokładniejszych danych) o pomiarze, <li>utworzenie aktywnej flizy z danym pomiarem (tylko pod Windows) </ol>  Podwójne dotknięcie wiersza jest tożsame z wybraniem z menu żądania pokazania szczegółów (dla Android, jest to jedyna możliwość ich zobaczenia).|

### Tiles

|||
| ---- | ---- |
| [[img/smog-guide-tile-alone.jpg]] |  Gdy z menu z poprzedniego obrazka wybierzemy komendę dodania flizy (kafelki), do ekranu startowego urządzenia (telefonu, tabletu, PC, itp.) zostanie dodana fliza. Na każdej z nich będzie podana bieżąca wartość (bez jednostki - nie ma na to miejsca) wraz z nazwą mierzonego parametru. Na przykład: <ol> <li>wartość, czyli 84 (tu: procent), <li>nazwa parametru, czyli zachmurzenie, <li>najbardziej odczuwalne trzęsienie ziemi, <li>poziom zanieczyszczeń PM<sub>2.5</sub> <li>indeks ultrafioletowy </ol> System Android nie ma funkcjonalności Live tiles (aktywne kafelki), a więc ta funkcjonalnośc działa tylko na Windows - na telefonie, tablecie, PC, itd., ale niestety nie na XBox.|
| [[img/smog-guide-tile-group.jpg]] |  Oczywiście, kafelki można połączyć w grupę, co uczyni je mniejszymi (zajmą mniej miejsca), ale i będą mniej czytelne: <ol> <li>grupa z tych samych pomiarów, które były poprzednio - mało czytelne  </ol> |
| [[img/smog-guide-tile-groupexp.jpg]] |  Ale grupę można rozwinąć, i wtedy wartości znów są wyraźnie widoczne. |

### szczegóły

|||
| ---- | ---- |
| [[img/Smog-guide-mainpage-details-1.jpg]] |  Najprostsza wersja okienka szczegółów związana jest z danymi Foreca, jednak struktura jest zawsze taka sama: <ol> <li>informacja o źródle danych, <li>informacja dodatkowa (tu: wskazanie miejsca, gdzie panuje rekordowa temperatura), <li>dane pomiaru, <li>przycisk kopiowania pokazanej treści do Clipboard, <li>zamknięcie okienka. </ol>|
| [[img/Smog-guide-mainpage-details-2.jpg]] |  Bardziej skomplikowane dane pokazywane są np. przy źródle Airly: <ol> <li>informacja o źródle danych i czujniku, z którego pochodzą dane, <li>informacja adresowa, oraz odległość do czujnika, <li>dane pomiaru (godzina, pomiar i aktualna wartość), <li>przeliczona przez aplikację wilgotność względna w pomieszczeniu (zob. dokładniejszy opis powyżej). Do wyliczenia wykorzystywane są dane Airly (temperatura oraz wilgotność zewnętrzna) oraz dane z Ustawień (kubatura pomieszczenia i zakładana temperatura). </ol> | 
| [[img/Smog-guide-mainpage-details-5.jpg]] | Czasem wraz z aktualnymi danymi możemy zobaczyć jaki poziom jest normalny, a jaki - ponad, bądź poniżej normy. Aplikacja korzysta z tych danych przy pokazywaniu powiadomień, przy rzekach będzie to: jeden wykrzyknik przy poziomie wody niskim oraz ostrzegawczym, a więcej wykrzykników przy przekroczeniu stanu alarmowego. |
| [[img/Smog-guide-mainpage-details-4.jpg]] |  Gdy dany pomiar ma określone przez WHO/EU limity, są one zaprezentowane wraz z danymi.|
| [[img/Smog-guide-mainpage-details-3.jpg]] |  Prezentowana informacja o trzęsieniach ziemi ma następujące informacje: <ol> <li>o miejscu trzęsienia ziemi (najsilniej odczuwanego, a dla sumy: najsilniejszego), <li>o sile trzęsienia ziemi (w epicentrum najsilniej odczuwanego, a dla sumy: w epicentrum najsilniejszego), <li>przeliczenie wyzwolonej energii, w tym - na anihilowaną materię, <li>dla najsilniej odczuwanego trzęsienia, otwarcie mapki wycentrowanej na epicentrum (nie działa w telefonach Windows, dlatego prezentuję zrzut ekranu z PC) </ol> |

### MainPage

|||
| ---- | ---- |
| [[img/Smog-guide-mainPage-CmpFav.jpg]] |  Ostatnią funkcjonalnością jest możliwość porównania stanu środowiska - aktualnie zaprezentowanej na ekranie aplikacji (a więc ekran nie może być pusty), oraz jednego z wcześniej zapisanych punktów. <ol> <li>przycisk otwarcia menu porównywania, <li>lista zapisanych punktów (ulubionych). </ol> |
| [[img/Smog-guide-comparison.jpg]] |  Po wybraniu punktu, aplikacja doczyta dla niego dane, i zaprezentuje w następujący sposób: <ol> <li>dane, które nie podlegają porównaniu, zostaną bez zmian (tzn. będzie pokazany stan taki jak przed uruchomieniem porównywania), <li>dane, które są takie same dla obu, będą zaprezentowane ze znakiem równości, <li>... ale należy pamiętać, iż ze względu na ograniczoną szerokość ekranu, czasem druga wartość może zostać ucięta, <li>dane, które się różnią, będą zaprezentowane z odpowiednim znakiem (mniejszości lub większości). W pierwszej kolumnie znajdują się dane sprzed wywołania porównywania, a w drugiej - z wybranego do porównania punktu. </ol> |

Zobacz także [politykę prywatności](privacy-policy)