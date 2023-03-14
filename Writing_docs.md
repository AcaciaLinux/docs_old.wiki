# Writing documentation for the AcaciaLinux Wiki

Writing docs for the AcaciaLinux Wiki requires some rules to be followed:

### References to other docs have to be absolute

If you want to reference another doc using the markdown reference, you have to prefix `/` and then supply the absolute path from the root of the wiki.
```
Home.md
Installation.md
Installation/Article.md
Installation/Subcategory/Subarticle.md
```
If you want to reference `Subarticle.md` from `Article.md`, you have to supply `/Installation/Subcategory/Subarticle.md` to the URL. URLs that do not start with `/` get interpreted as external URLs and resolve normally.
