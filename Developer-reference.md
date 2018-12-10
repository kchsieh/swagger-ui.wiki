## build new dist files
```
> # check out the release from log history
> # create new branch and make the changes
> npm install
> npm build
> # commit changes
> # push new branch to github
> # on github.com, tag the release (same release number plus '-ucberkeley') as for UC Berkeley 
```
## run into issue when doing npm install (installing node-sass error)
```
> npm install node-sass
> npm audit fix --force
> npm run dev
> # to stop the webpack server: Ctrl-C
```
