# API Version 2

## General Information about the API

The API provides Json formatted data models and are as self-explanatory as possible, if you have any questions you can join our Discord and we try to help.

All API endpoints currently use GET.

Even though the API is versioned, it can still change at any time without further notice. Hopefully there will be only fixes, but you have been warned :)

Do you have Ideas for more endpoints? Join our Discord or make an issue on our Github repository to tell us :)

## Information Regarding Version 2

Altough version 2 of the API is available, it still remains beta for now. Due to this version 2 may be subject to change in the future. As of now this version contains all endpoints from v1. The only additional features at the moment are the **packs endpoint** and fields for **rarity color** and **rarity order**

## Base URL
```
/api/v2/
```

## Packs

Results in a list of all packs listed on the website. The four real world prices for each pack get updated every hour starting at XX:00

```
/api/v2/packs
```

## Rarities

Results a list of all rarities, their colors and their order in the tech tree

```
/api/v2/rarities
```

## Factions

Results a list of all factions

```
/api/v2/factions
```

## Types

Results a list of all types

```
/api/v2/types
```

## Categories

Results a list of all categories

```
/api/v2/categories
```

## Items

Results a list of items, optionally filtered by parameters.

```
/api/v2/items
/api/v2/items?rarity=&category=&faction=&removedItems=&metaItems=&query=
```

Optional Parameters
```
rarity : filters by rarity
category : filters by category
faction : filters by factions
removedItems : shows removed items (default false)
metaItems : shows meta items (default false)
query : search string
```

Filters except the search query are omitted if they do not match one of the corresponding options.
Use the designated endpoints (described above) to get a list of possible options.

Examples
```
/api/v2/items?query=shotgun
/api/v2/items?rarity=rare&category=weapon
```

## Item

Results one item.

```
/api/v2/item/{item}
```

Mandatory Parameter
```
{item:int} : item id
```

Examples
```
/api/v2/item/1
```

## Recipe

Results the recipe of the given item. Includes the item and item stats for the item itself.

The recipe data structure is kind of complex and consists of all fields, we need on our site.

```
/api/v2/recipe/{item:int}
```

Mandatory Parameter
```
{item:int} : item id
```

Examples
```
/api/v2/recipe/1
```

## Recipe Deep

Results the recipe of the given item. Includes the item and item stats for the item itself.

Recursively results all the ingredients for the items ingredients too.

```
/api/v2/recipe-deep/{item:int}
```

Mandatory Parameter
```
{item:int} : item id
```

Examples
```
/api/v2/recipe-deep/1
```

## Market

Results the market data in the form of an array. The First column is the timestamp and the second is the raw data value.

```
/api/v2/market/{name}/{id:int}
```

Mandatory Parameters
```
{name} : market column (sellprice, buyprice, selloffers, buyorders)
{item:int} : item id
```

Optional Parameters
```
unixTimestamp : use unix timestamps instead of the datetime type
```

```
/api/v2/market/buyprice/1
/api/v2/market/selloffers/1?unixTimestamp
```

Please note that prices are not formatted and are represented by full decimal values.

So to format, just divide by 100. For Example: `5125 / 100 = 51.25`

## Market All

Results all columns of market data in the form of an array.

```
0 = id
1 = sellprice
2 = buyprice
3 = selloffers
4 = buyorders
5 = datetime
6 = UNIX_TIMESTAMP(datetime)
```

```
/api/v2/market-all/{id:int}
```

Mandatory Parameters
```
{item:int} : item id
```

Optional Parameters
```
startTimestamp : retrieve records starting from specified unix timestamp
endTimestamp : limit results to records preceding specified unix timestamp
```

```
http://localhost/api/v2/market-all/1
http://localhost/api/v2/market-all/1?startTimestamp=1509995910&endTimestamp=1509996509
http://localhost/api/v2/market-all/1?startTimestamp=1509995910
http://localhost/api/v2/market-all/1?endTimestamp=1509996509
```

Results are limited to 40000 records.