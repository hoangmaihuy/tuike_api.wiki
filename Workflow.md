Enviroment:
- TEST: [http://elective-api-test.herokuapp.com/](http://elective-api-test.herokuapp.com/)
- LIVE: [http://elective-api.herokuapp.com/](http://elective-api.herokuapp.com/)

There are 3 important branches:
- `master` for stable code, protected
- `test` for testing your code, unprotected
- `release` for deploying stable code, protected

**Protected branch**: you can't directly push or merge to protected branch. All changes have to be reviewed by code owner (me) via a `pull request`.

Steps to develop new feature:
- Check out new branch from `master`, branch name should be meaningful and describe new feature, like `login_page`, `search_class_page`,...
- Work on your own branch
- When you finish testing on local environment, merge your branch into `test`
- GitHub Actions will automatically build `test` and deploy on Heroku, you should check build status via GitHub Actions tab
- Re-test to make sure your code work on test environment
- If you are confident in your code, make a pull request to merge `master`
- If your pull request are accepted, I will merge your code to `release` and you should check new feature again on live environment

