# How the translation process works 

- add new resources to the main languages resource files which are using English - the files are located in this folder https://github.com/Plant-for-the-Planet-org/treecounter-app/tree/develop/app/locales/en
- once the pull request with new resources is merged into the default branch, the resources will be imported into https://translate.lingohub.com/plant-for-the-planet/dashboard
- the translation tool will create pull requests in the default branch with new translations (adding the resource files in other languages)
- after the pull request of the translation tool is merged, the default branch can be used to do a release 