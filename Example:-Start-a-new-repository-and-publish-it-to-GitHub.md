## Initialize repo
$ git init rest-api
$ cd rest-api

## Download and extract files into new repo folder manually

## Add files to source control and commit them to stage
git add .

git commit -m 'rest-api first version files'

## Provide and set the path for the repository created on Github
git remote add origin https://github.com/danielsbezerra/geogram.git

git remote set-url origin https://github.com/danielsbezerra/geogram.git

## Create repo on Github manually if you don't find it

## Push changes to Github
git push --set-upstream origin master