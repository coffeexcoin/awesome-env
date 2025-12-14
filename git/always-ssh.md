## Git: Always use SSH

Never accidentally `git clone` via HTTP again

Credit: [@colinhacks: X](https://x.com/colinhacks/status/1999747869600022805)
```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

```
$ git clone https://github.com/coffeexcoin/awesome-env
Cloning into 'awesome-env'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

$ cd awesome-env/
$ git remote -v
origin	git@github.com:coffeexcoin/awesome-env (fetch)
origin	git@github.com:coffeexcoin/awesome-env (push)