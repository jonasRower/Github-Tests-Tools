## Jak se dostanu na úroveň Documents v MinGW?
$ cd /c/users/jonas/OneDrive/Dokumenty
<br><br>

## Instalace textového editoru
$ pacman -S vim <br>
$ vim --version
<br><br>

## Instalace git
$ pacman -S git <br>
$ git --version
<br><br>

## Klonování projektu z Gitu do dané složky + vstup do složky (kterou klonujeme)
$ git clone hhttps://github.com/jonasRower/Github-Tests-Tools.git
$ cd Github-Tests-Tools
<br><br>

## Editace ve vim
- Do režimu pro editaci, napíšeme i <br>
- Pro výstup z editace, stiskneme Esc <br>
- Pro uložení a uzavření editoru, napíšeme :wq
<br><br>

## Editujeme řádek ve vim
Změníme řádek v editoru na např:<br>
toto je test3
<br><br>

## Před commitem musíme:
$ git add test.txt
<br><br>

## Committujeme soubor
$ git commit -m "Zmenen text"
<br><br>

## Pokud naskočí chyba: *** Please tell me who you are.
Postup je zde: <br>
https://stackoverflow.com/questions/11656761/git-please-tell-me-who-you-are-error

