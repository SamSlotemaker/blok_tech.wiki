## Github
Github is een online platform, dat gebouwd is rond het git-versiebeheer systeem. Gebruikers kunnen via github hun code delen en hier samen of alleen aan werken.

## Git
om een aan te geven op welke username je werkt, kun je
git config --global user.name "name" en user.email "email" gebruiken.

Om van een project een git repository te maken gebruik je:
git init

Om een repository naar jouw computer te halen gebruik je:
git clone [url]

Om te zien welke bestanden er gewijzigd zijn, gebruik je: 
git status

Check de commit history:
git log

Bestanden toevoegen:
git add [file]
git add . (voegt alle gewijzigde bestanden toe)

Een commit plaatsen:
git commit -m "commit message" 

Een branch toevoegen: 
git branch [branch-name]

Aangeven naar welke git URL je linkt:
git remote add [alias] [url]

Check veranderingen in de repository:
git fetch

Check en merge veranderingen:
git pull

De lokale commits pushen naar de geselecteerd repository branch:
git push

## .gitignore
Gitignore is een bestand waarin de gebruik aangeeft welke bestanden niet meegepusht mogen worden naar de repository.
Dit zijn over het algemeen mappen als node_modules, maar ook bestanden die gebruikers niet mogen zien, zoals gebruikers info. 