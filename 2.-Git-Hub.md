## Github
Github is een online platform, dat gebouwd is rond het git-versiebeheer systeem. Gebruikers kunnen via github hun code delen en hier samen of alleen aan werken.

## Git
1. om een aan te geven op welke username je werkt, kun je
```
git config --global user.name "name" en user.email "email" gebruiken.
```

2. Om van een project een git repository te maken gebruik je:
```
git init
```

3. Om een repository naar jouw computer te halen gebruik je:
```
git clone [url]
```

4. Om te zien welke bestanden er gewijzigd zijn, gebruik je: 
```
git status
```

5. Check de commit history:
```
git log
```

6. Bestanden toevoegen:
```
git add [file]
git add . (voegt alle gewijzigde bestanden toe)
```
7. Een commit plaatsen:
```
git commit -m "commit message" 
```

8. Een branch toevoegen: 
```
git branch [branch-name]
```

9. Aangeven naar welke git URL je linkt:
```
git remote add [alias] [url]
```

10. Check veranderingen in de repository:
```
git fetch
```

11. Check en merge veranderingen:
```
git pull
```

12. De lokale commits pushen naar de geselecteerd repository branch:
```
git push
```

## .gitignore
Gitignore is een bestand waarin de gebruik aangeeft welke bestanden niet meegepusht mogen worden naar de repository.
Dit zijn over het algemeen mappen als node_modules, maar ook bestanden die gebruikers niet mogen zien, zoals gebruikers info. 