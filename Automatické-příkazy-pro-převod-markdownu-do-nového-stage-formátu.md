# Uspořádaný nepřehledný seznam kroků

```
sed -i 's/^!/::fig/' $soubor #Obrázky
sed -i 's/assets/src=assets/' $soubor #Interní odkazy na soubory, např. data k úkolům
sed -i 's/(\(src=assets[^)]*\))/{\1}/g' $soubor #U interního linku na soubor nahradí kulaté závorky za složené
sed -i 's/}{.fig .fig-/ size=/' $soubor #Nový formát pro zadání velikosti obrázku
```

Skript prevod.sh:
```
#!/usr/bin/bash

sed -i '/\[\[\[ excs.*/,/\]\]\]/s/- \(.*\)/::exc[excs>\1]/' $1 #Puvodně byly mezi mezi [[[ a ]]] odkazy na cvičení - převod na nový formát
sed -i 's/\[\[\[ excs/##/' $1 #Vytvoří nadpis pro kapitolu Cvičení
sed -i '/\]\]\]/d' $1 #Smaže koncové ]]]
```
Použití
```
$ find -name '*.md' -exec ./prevod.sh {} \;
```

Nahrazení tagu `term` novou syntaxí
```
find -name '*.md' -exec sed -i 's/<term \(.*\)>/:term{\1}/g' {} \+
```

Nahrazení tagu `<var>` za backtick `` ` ``
```
find -name '*.md' -exec sed -i 's/<var>/`/g' {} \+
find -name '*.md' -exec sed -i 's/<\/var>/`/g' {} \+
```