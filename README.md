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

```bash
git submodule update --init --recursive
```

Install the dependencies

```bash
snap install dart-sass
```

### How to create new posts

Run the following command:

```bash
hugo new path_to_content/index.md
```

Example:

```bash
hugo new content/blog/life-of-a-programmer/2026/coding-is-not-art/index.en.md
```

### How to deploy

This is for myself, I sometimes left writing for a while and forget how to deploy the site. There a 8 steps.

1. Switch to the development branch and make the changes.

```bash
git checkout development
```

2. Test the changes with hugo

```bash
./server.sh
```

3. Once the changes are done, add them to the staging area.

```bash
git add .
```

4. Commit the changes.

```bash
git commit -m "docs(post): add x post"
```

5. Deploy the changes to GitHub pages.

```bash
./deploy.sh
```


> I also should upload the changes from the development branch.

**And that's it! The changes will be available after a minute or more.**
