
# process pour collaborer ensemble (peut etre ameliorer, ouvert a la discussion)

1. Créer une nouvelle branche pour sa feature `git checkout -b name-of-branch`
ex : git checkout -b improve-compression-arbre-quaternaire

> 👩‍💻👨‍💻 - coder sa feature sur sa branche 👩‍💻👨‍💻
2. Une fois terminé,on met nos changement en cache avec `git stash` pour pouvoir retourner sur master `git checkout master`
3. on récupère les logs des derniers changement qui ont eu lieux sur master `git fetch` puis `git pull`
4. on retourne sur notre branche `git checkout nom-de-la-branche`
5. on rebase notre branche sur master pour prendre en compte les derniers changements, `git rebase origin/master`
> 🤳🤙 - si conflit il y'a, discussion on auras 🤳🤙
6. et on recupere nos changement de la cache `git stash pop`
7. on push nos dernier changement sur notre branche `git push` sans oublier `git add .` et `git commit -m "msg de commit"`
8. on crée une nouvelle pull request depuis github.
9. on passe le ticket dans to be reviewed et on mp le collegue avec `PR nom du ticket "lien de la PR"`
10. si commentaires de notre collegue il y'as:
    - soit on defends notre maniere de faire
    - soit on applique les retour du collegue 
11. On merge sur master les changement, depuis github.
12. end
