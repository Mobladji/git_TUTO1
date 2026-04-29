Dcoumentation du repo

'''bash
git init
git remote add origin SSH_REPO
'''

## creation de nouvelle branche
'''bash
git checkout -b "develop"
git status 
git add README.md
git commit -m "ajout d'une nouvelle branche"
git push origin develop 
'''

## renvoie des modifs sue le main 
'''bash
git chekout main
git merge develop 
git push origin main
'''