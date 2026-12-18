# Final Assignment notes

## Questions

- Melyik évekből hogyan vannak az adatok? **KÉSZ**

  - Itt alapvetően az, hogy nőtt-e az adatok száma, amiből lehetett dolgozni? Hogyan alakult a per entity reportolás (nőtt, csökkent, stagnált?)

  - Vannak-e jól látható inflexiós pontok?

- Van-e eltérés a reportolási arányban az entity typeok között? Mondjuk felteszem, hogy a gov bodyk gyakrabban reportoltak? **KÉSZ**

  - Évente, átlagos és medián reportok száma per entity_type, ezeket spaghetti plotra, ahol a color lenne az entity type
    - *Itt amúgy az látszik, hogy a nation state mindig gyakrabban reportoltak összességében, a legrosszabb a state-owned entity viszont felzárkózott idővel a magáncégekhez. Ami érdekes lenne, **hogy milyen statek voltak azok, amik először elkezdtek reportolni?És mi vezethetett oda, hogy 1945 körül ezek megszűntek?** Voltak olyan statek, mint mondjuk harmadik birodalom, amik egyszerűen megszűntek vagy lehet, hogy már nem volt arra kapacitás, hogy reportoljanak gyakrabban a háború évei miatt?*
    - *Még az látszik, hogy 1913-ig csak valamelyik SZU ország reportolt (gondolom Oroszország), majd 28-ig még Lengyelország, utána pedig Kína is beállt a sorba.*

- Éves mean emission hogyan alakul? –\> ez megvan

- Átlagosan össz emission és mean emission hogyan alakult az évek során? Min/max emission hogyan alakult az évek során? – ezt most kihagyom

- Resource type és emission között van-e valamilyen kapcsolat? – annyiban van, amennyiben a production-nel is - Ez technically kész

- Production unit és emission között van-e valamilyen kapcsolat?

- 

- Amit nem teljesen értek amúgy, hogy az emission-t hogyan számolták ki. Gondolom valahogy a production meg a fő profil alapján becsülték meg?

  - Westmoreland Mining évente mindig 3 reportot adtak be.

## Notes

- Itt volt a évenkénti entity issue. Itt a megoldás nekem az volt végül, hogy először group year&entity-re, ott summarise n() ami megadja az entity/year számot, tehát, hogy hányszor reportoltak egy évben. Utána kell évenként megnézni azt, hogy az entity/year/report számok hogyan alakultak és hogy hány sor van évenként. Utóbbi megadja majd az entity számot, előbbi pedig megmutatja majd, hogy volt-e valamilyen változás a reportolási gyakoriságban.
