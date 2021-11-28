### Skapa ssh-nyckel
Först genererar vi en ssh-nyckel

    ssh-keygen

Sen bestämmer vi var vi vill att nyckeln ska sparas, genom att klicka enter så väljs denna mappen automatiskt

    Enter file in which to save the key (/Users/olibi/.ssh/id_rsa):

Efter det bestämmer vi lösenord

    Enter passphrase (empty for no passphrase):

### Koppla github repo till lokalt repo/mapp

Om vi vill ha en README fil kan vi skriva detta kommando

    echo "# Prov" >> README.md

Sen skapar vi ett lokalt repo/initierar vår mapp så Git ser det som ett repo

    git init

Sen kan vi lägga till README så att den är redo för att bli commitad

    git add README.md

Sen commitar vi denna ändringen

    git commit

Sen kan vi pusha ändraingen så den hamnar på github

    git push -u origin main (Används bara första gången annars "git push")

Hej pappa
