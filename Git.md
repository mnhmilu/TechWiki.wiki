## How to clone existing repo and push to new repository?

<details>

```shell

git clone https://github.com/example/repo.git
cd repo
git remote remove origin
git remote add origin <new-repository-url>
git push -u origin main

```
</details>


