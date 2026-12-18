# My personal blog
Hi, my name is Francisco Torres, this is my personal blog. If you want to contact me, please visit https://deimoshall.dev/contact.

## Getting started

Clone this repository.

Using HTTPS:

```bash
git clone https://github.com/DeimosHall/Blog.git
```

Using SSH:

```bash
git clone git@github.com:DeimosHall/Blog.git
```

Get the theme by updating the git submodules

```
git submodule update --init --recursive
```

Install the dependencies

```
snap install dart-sass
```

### How to deploy

This is for myself, I sometimes left writting for a while and forget how to deploy the site. There a 8 steps.

1. Switch to the development branch and make the changes.

```
git checkout development
```

2. Test the changes with hugo

```
./server.sh
```

3. Once the changes are done, add them to the staging area.

```
git add .
```

4. Commit the changes.

```
git commit -m "docs(post): add x post"
```

5. Deploy the changes to GitHub pages.

```
./deploy.sh
```


> I also should upload the changes from the development branch.

**And that's it! The changes will be available after a minute or more.**
