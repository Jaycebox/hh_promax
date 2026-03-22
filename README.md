
# hh_promax
hh_promax is a good theme of hugo. The only user of hh_promax is me.

hh vs hh_promax
- in hh, you can see the basic hugo themes, we use min file to build it.
- in hh_promax, you can see the real themes i want to show you.

## Installation
I can install hh_promax by run this code on hugo site path:  
```
cd themes git clone https://github.com/Jaycebox/hh_promax
```
or
```
cd themes git submodule add https://github.com/Jaycebox/hh_promax.git
```

hh_promax need `hugo.toml` shoud like this

```
baseURL = 'https://example.org/'
languageCode = 'en-us'
title = 'My New Hugo Site'
theme = "Hh_promax"

[[menu.main]]
name = "博客"
url = "/posts/"
weight = 1

[[menu.main]]
name = "项目"
url = "/portfolio/"
weight = 2

[[menu.main]]
name = "关于我"
url = "/about/"
weight = 3
```

i suggest my hugo project's `content` dir like this
```
|- content\
|-- about\
|---- _index.md
|-- portfolio\
|---- _index.md
|---- portfolio1.md
|---- portfolio2.md
|-- posts\
|---- _index.md
|---- post1.md
|---- post2.md
```

## License
You can do anything.



