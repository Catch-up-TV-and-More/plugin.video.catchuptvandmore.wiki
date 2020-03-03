# We need you

Catch-up TV & More is a personal/free time project, we maintain-it, fix-it and improve-it only on our free time.

Because there are more and more contents available it is not possible for us to check every day that all channels of all countries are still working. This is why we count on our users (and we want to say you thank you for that) to send us bugs reports in order to keep the add-on working.

Also, if like us you have some Python skills and want to add a new TV channel or improve an existing one, fix a bug or add a new feature, we encourage you to fork this project and open a pull request! If you have any question or if you need help to start you can count on us (we speak French and a little bit English).

# Add-on structure

Catch-up TV & More is structured in multiple levels of menus:

```
CuTV&M
|
|-- Live TV
|   |
|   |-- France
|   |   |
|   |   |-- TF1
|   |   |-- France 2
|   |   `-- [...]
|   |
|   |-- Belgium
|   |   |
|   |   `-- [...]
|   |
|   `-- [...|
|
|-- Catch-up TV
|   |
|   `-- [...]
|
|-- Websites
|   |
|   `-- [...]
|
`-- Favourites
```

Each menu of each level of the add-on is given by the `menu` dictionary in the python files of the `plugin.video.catchuptvandmore/resources/lib/skeletons` folder 

_e.g. The root menu in given by `root.py` and the French catch-up tv menu is given by `fr_replay.py`_.

# How to contribute

TODO