process pour collaborer ensemble (peut etre ameliorer, ouvert a la discussion)
Créer une nouvelle branche pour sa feature git checkout -b nameofbranch ex : git checkout -b improve-compression-en-arbre-quaternaire

👩‍💻👨‍💻 - coder sa feature sur sa branche 👩‍💻👨‍💻

Une fois terminé,on met nos changement en cache avec git stash pour pouvoir retourner sur master git checkout master
on récupère les logs des derniers changement qui ont eu lieux sur master git fetch puis git pull
on retourne sur notre branche git checkout nom-de-la-branche
on rebase notre branche sur master pour prendre en compte les derniers changements, git rebase origin/master
🤳🤙 - si conflit il y'a, discussion on auras 🤳🤙
et on recupere nos changement de la cache git stash pop
on push nos dernier changement sur notre branche git push sans oublier git add . et git commit -m "msg de commit"
on crée une nouvelle pull request depuis github.
on passe le ticket dans to be reviewed et on mp le collegue avec PR nom du ticket "lien de la PR"
si commentaires de notre collegue il y'as:
soit on defends notre maniere de faire
soit on applique les retour du collegue
On merge sur master les changement, depuis github.
end