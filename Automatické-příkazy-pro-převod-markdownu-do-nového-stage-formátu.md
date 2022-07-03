## Skript `prevod.sh`
```
#!/usr/bin/bash

sed -i 's/^!/::fig/' $1 #Obrázky
sed -i 's/assets/src=assets/' $1 #Interní odkazy na soubory, např. data k úkolům
sed -i 's/(\(src=assets[^)]*\))/{\1}/g' $1 #U interního linku na soubor nahradí kulaté závorky za složené
sed -i 's/}{.fig .fig-/ size=/' $1 #Nový formát pro zadání velikosti obrázku

sed -i '/\[\[\[ excs.*/,/\]\]\]/s/- \(.*\)/::exc[excs>\1]/' $1 #Puvodně byly mezi mezi [[[ a ]]] odkazy na cvičení - převod na nový formát
sed -i 's/\[\[\[ excs/##/' $1 #Vytvoří nadpis pro kapitolu Cvičení
sed -i '/\]\]\]/d' $1 #Smaže koncové ]]]

sed -i 's/<term \(.*\)>/:term{\1}/g' $1 #Nahrazení tagu term novou syntaxí

```
Použití
```
$ find -name '*.md' -exec ./prevod.sh {} \;
```

Nahrazení tagu `<var>` za backtick `` ` ``
```
find -name '*.md' -exec sed -i 's/<var>/`/g' {} \+
find -name '*.md' -exec sed -i 's/<\/var>/`/g' {} \+
```