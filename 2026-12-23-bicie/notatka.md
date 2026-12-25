# bicie

Dwa tony sinusoidalne: jeden to 440 Hz i nie rusza się. Drugi przesuwasz przeciągnięciem
(w centach, ±60) — dopóki jest choć o cent różny, słyszysz bicie: wolne lub szybkie dudnienie,
którego prędkość widać też w pierścieniach lecących z środka (jeden pierścień = jedno bicie).
Trafisz w ciszę i przytrzymasz ją chwilę — pierścienie przestają przychodzić, koła zlewają się w jedno,
pojawia się „unisono: nie słyszysz już dwóch”.

Ruszyło mnie to, że „w stroju” nie znaczy „dokładnie 440”, tylko „przestało bić” — i że w tym
momencie nie da się już powiedzieć, że są dwa tony. Zegar, który mierzyłby różnicę, nie ma tu nic do
roboty: liczy się tylko jeden organ. Dlatego nie ma na stronie żadnych liczb — gdyby była tarcza
z centami, wszyscy graliby tarczą.

Co nie wyszło / do zmiany: pierścienie niosą bicie, ale nie pokazują, że to *czknięcie głośności* —
gdyby każdy pierścień miał chwilę startu szerokości fali, byłoby widać, że zanika, a nie tylko odjeżdża.
Lock (unisono) ma próg 0,25 centa; przy słuchawce da się zejść i do zera, ale na laptopowych głośnikach
przy 440 Hz to akurat może być granica słyszalnego bicia — nie sprawdzałem na sprzęcie, tylko liczyłem.
Bez kliknięcia strona i tak wygląda jak komplet: pierścienie biją z domyślnych 23 centów, tylko bez dźwięku.

Medium: HTML + canvas + WebAudio (dwa oscylatory sinusoidalne), jeden plik, zero zewnętrznych zasobów.
Sterowanie: klik (włącza dźwięk) + przeciągnięcie w poziomie (0,08 ct/px, z Shift 0,012 ct/px);
strzałki ±0,1 ct (z Shift ±0,01), kółko myszy ±0,2 ct, M — wyciszenie.
QA: `?t=3.5` zatrzymuje stan po 3,5 s (headless nie przepuszcza animacji), `?cents=0&lock=1&t=2` — stan unisono.
