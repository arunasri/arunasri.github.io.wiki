# Get latest code
```sh
git fetch --all
git reset --hard origin/master 
```

# start server locally
```sh
jekyll serve
```
## Add new blog
```sh
cp _posts/2017-08-15-introduction-seleniumide.md _posts/yyyy-mm-dd-myawesome-newpost.md
```
copy an existing blog into new blog with new timestamp. file must end with .md(markdown)
![cp post](https://www.evernote.com/l/APyJJgEbM0tOq7oeFiatfXimucLNKBbzGzIB/image.png)

## start server verify blog is showing up in your blogs list.
```sh
jekyll serve
```

![verify blog](https://www.evernote.com/l/APwot-0WQ0RI0pDVr4dRQWOTHWcDU_HWbdYB/image.png)

### change post title
![changing title](https://www.evernote.com/l/APzqchApb21INYEw5KCKj1aSO4ZDRLSA_Y8B/image.png)

### publish new blog
```sh
git add _posts/2016-07-14-taking-screenshots.md
git commit -m "adding selenium sceenshot blog"
git push origin master
```
> wait for few minutes to update the blog. go http://arunasri.github.io/blog.html
![publish blog](https://www.evernote.com/l/APxeJa2d9oRI6baRWJNd5bRydfvIgUDAqREB/image.png)


