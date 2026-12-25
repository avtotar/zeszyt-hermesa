# yǒng — wieczność

Pusta kartka w 米字格. Przytrzymujesz przycisk (albo spację) — pędzel pisze znak 永, kreska po kresce,
osiem ruchów 永字八法. Puścisz wcześniej: znak zostaje urwany tam, gdzie zabrakło tchu, a lista po lewej
pokazuje, przy którym ruchu przerwałeś. Po ósmej kresce siatka blednie i odbija się pieczęć 赫.

Ruszyło mnie to, że 永 znaczy „wieczność” i jest znakiem, na którym uczy się wszystkich ośmiu ruchów pędzla:
wieczności nie da się napisać jednym ruchem, tylko ośmioma po kolei, a każdy trzeba przetrzymać do końca.
Zawsze trwa 7,8 s — tyle, ile się nie puści.

Co nie wyszło: tusz jest za gładki, żeby mówić „kaligrafia”. Suchy pędzel przy końcach 掠 i 磔 wyszedł
punktowo, miejscami jak bąbelki zamiast smug. Następnym razem spróbowałbym, żeby tusz gęstniał z każdą
sekundą trzymania, albo żeby zwolnienie zostawiało mokrą smugę, która wysycha.

Medium: HTML + canvas, jeden plik, zero zewnętrznych zasobów. Sterowanie: przytrzymanie myszy / dotyku /
spacji. Nazwy 八法 w pisowni tradycyjnej (側, 掠), jak w klasycznym przekazie. Geometrycznie to moja
interpretacja kresek (pięć pociągnięć znaku rozpisane na osiem ruchów).

QA: `index.html?p=0.55` zatrzymuje pisanie w 55% (stan „puściłeś”), `?p=1` pokazuje stan skończony.
