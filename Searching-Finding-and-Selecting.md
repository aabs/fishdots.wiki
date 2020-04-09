## Prerequisites

### Full Text Search

Full text search is performed using the `silver searcher` utility.

Install using

```
sudo apt install silversearcher-ag
```

### File search

File searching is performed using the standard unix `find` function

### Selection

Selection is typically performed using the [`dialog`](https://invisible-island.net/dialog/) utility.

Install using

```
sudo apt install dialog
```

## `fishdots_search <root_path> <pattern>`

Find file by full text search `pattern` within the `root_path` folder

## `fishdots_find <root_path> <pattern>`

Find item by name search `pattern` within the `root_path` folder

## `fishdots_find_select <root_path> <pattern>`

Find item by name search `pattern` within the `root_path` folder and select using a menu

## `fishdots_search_select <root_path> <pattern>`

Find item by full text search `pattern` within the `root_path` folder and select using menu

