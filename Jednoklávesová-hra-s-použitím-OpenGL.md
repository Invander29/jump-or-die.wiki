#  Jednoklávesová hra s použitím OpenGL
## projekt do PGR(Počítačová grafika)
![](http://s017.radikal.ru/i408/1612/c8/7fb74fbf4e72.jpg)
 
<p align="right">* Daria Serebrianska, xsereb00</p>
<p align="right">* Pavel Režňák, xrezna02</p>
<p align="right">* Martin Tomovič, xtomov01</p>

<b>Zadání</b>

Úkolem projektu bylo vytvořit jednoduchou jednoklávesovu hru, což by umožnilo  prokázat znalosti týmu získané v průběhu studia z discipliny "Počítačová grafika".

<b>Mechanika hry</b>

Základem mechaniky hry sloužila hra Frogger.
 
<a href="https://en.wikipedia.org/wiki/Frogger">Frogger</a> (フロッガー) - videohra žánru arkáda-logická hra vyvinuta Konami a uvolněna  Sega a Gremlin Industries společnosti v červnu 1981, podloubí, v Japonsku a v říjnu, že v Evropě stejném roce. Hra se stala velmi populární a pokračuje být dotisk pro mnoho herních systémů a počítačů .

Ale my jsme se inspirovali především modernější analogem s podobnými mechaniky, a to <a href="https://play.google.com/store/apps/details?id=com.yodo1.crossyroad&hl=ru">CrossyRoad</a>,tento hra byla je novější   a orientována na mobilní platformy,co dalo možnost přidat rostoucí úrovně složitosti a zjednodušení úrovně generace.

Já bych se chtěla zmínit, že jsme také inspirovali populární herní mechaniky <a href="https://en.wikipedia.org/wiki/Flappy_Bird">FlappyBird</a>, kde je hlavním cílem hráče ne dosáhnout konce úrovně a sbírat co nejvíce bonusů, jak je to možné, a posunout tak daleko, jak je to možné.

<b>Programováni</b>

Jádrem našeho projektu je napsány pro projekt engin. Je vyroben v C ++. Pro praxe s modely(.obj) a textury (.png) bylí požity další knihovny.
* 	GLM pro práci s maticemi a vektory
* 	GLFW pro vytvoření okna a propojení s OpenGL
* 	GL3W jako minimalistická alternativa k GLEW
* 	LodePNG pro načítání PNG obrázků
* 	Externí projekt Tiny obj loader

<b>Grafika</b>

Grafika tohoto projektu je vyrobena v minimalistickém stylu, je to kvůli omezení velikosti konečného produktu,výsledkem z toho stalo, že v  projektu bylo  využito  6 modelů, z nichž 3 je systémový nápisy.
 V rámci projektu byly provedeno ještě několik modelu, ale z důvodu hmotnostního limity souboru ne měli možnost k jejich použití.