<p> Zunächst läd man sich xampp herunter, um die Datenbank als localHost zu nutzen. <br>
<br>
https://www.apachefriends.org/de/download.html
<br>
<br>
Beim Installieren benötigt man die Module Apache und MySQL. <br>
Nach fertiger Installation startet man bei Aktionen/Actions zunächst Apache, dann MySQL <br>
Danach drückt man den Admin-Button bei MySQL. <br>
Dann öffnet sich der localHost, der zunächst noch leer ist. <br>
Nun müssen wir die Datenbank "atdit" anlegen. <br>
<br>
Danach müssen vier Relationen angelegt werden. Alle varchar-Werte haben die Länge 100 <br>
1. Relation: "benutzer" mit den Attributen "id" (int, PRIMARY KEY), "email" (varchar, default: test@test.de), "name" (varchar), "niveau" (varchar), "password" (int) und "profilbild" (varchar, default: /test.png) <br>
2. Relation: "gruppen" mit den Attributen "gruppenid" (int, PRIMARY KEY), "gruppenname" (varchar), "niveau" (varchar) <br>
3. Relation: "gruppenzugehoerigkeit" mit den Attributen "gruppenid" (int, PRIMARY KEY), " gruppenname" (varchar), "id" (int) <br>
4. Relation: "parameter" mit den Attributen "userid" (int, PRIMARY KEY), "hoehenunterschied" (int), "streckenlaenge" (int) <br>
<br>
Nun muss man in der Relation "gruppenzugehoerigkeit" unter Struktur/structure gruppenid und id gleichzeitig zum Primärschlüssel machen. <br>
Hierbei wählt man die Zeilen "gruppenid" und "id" aus mit Häkchen und klickt auf Primary unter der Tabelle. Hier muss manuell bestätigt werden. <br>
<br>
Nun kann die App unter der Klasse Main gestartet werden und man muss sich Registrieren, damit der Nutzer von der Datenbank erkannt wird. <br>
<br>
bei Fragen bitte unter lukas.werner@sap.com melden! :) 

<p>