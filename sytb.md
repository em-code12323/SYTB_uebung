# 25-11-2026
## 1 Aufgabe
#!/bin/bash


x=$(stat --printf="%s" "$1")

test "$x" -gt 100  && echo "Datei zu groß"|| echo"ok"
## 2 aufgabe
#!/bin/bash
x=$(stat --printf="%s" "$1")

test "$x" -gt 100 && echo "Datei zu groß" || echo "ok "

## aufgabe 3
#!/bin/bash
test -d "$1" && { echo "Warnung: Verzeichnis existiert bereits"; ls -la "$1"; } || mkdir "$1"

## aufgabe 4
#!/bin/bash
datei="$1"
min="$2"
max="$3"

awk -F',' -v min="$min" -v max="$max" '$3 >= min && $3 <= max { print $0 }' "$datei" 

