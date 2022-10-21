# git commands

## git config
```
git config --global user.email "w3docs_email@example.com"
git config user.email "w3docs_email@example.com"
git config --global --add safe.directory <path>
```

## git index
```
git status
git add -all
git commit -m "xxx"
git push
git checkout -b BRANCH
git push --set-upstream REMOTE_ID BRANCH
```

## git remote
```
git remote add REMOTE_ID URL
```

## git clone
```
git clone URL
git clone --branch BRANCH  URL
git clone --single-branch --branch BRANCH URL
```

## Fetch/Pull Config
```+refs/heads/*:refs/remotes/origin/*```

## Pushing HEAD to specificed branch
```git push URL HEAD:BRANCH -f```