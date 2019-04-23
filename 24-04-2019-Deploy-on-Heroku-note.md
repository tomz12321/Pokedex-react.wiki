# Heroku build

Stackoverflow error messages:


[git-push-heroku-master-command-returns-fatal-could-not-read-from-remote-repo](https://stackoverflow.com/questions/20263321/git-push-heroku-master-command-returns-fatal-could-not-read-from-remote-repo)

[permission-denied-publickey-when-deploying-heroku-code-fatal-the-remote-end](https://stackoverflow.com/questions/4269922/permission-denied-publickey-when-deploying-heroku-code-fatal-the-remote-end)

[invalid-path-in-heroku](https://stackoverflow.com/questions/7252018/invalid-path-in-heroku)

[why-is-my-node-js-build-failing-because-of-conflicting-lock](https://kb.heroku.com/why-is-my-node-js-build-failing-because-of-conflicting-lock)

### If you use yarn:
* git rm package-lock.json
* git commit -m "Remove npm lock file"
* git push heroku master

### Cancel npm config:
$heroku config:set NPM_CONFIG_PRODUCTION=false

### Final
Remember to put config in repository !!
