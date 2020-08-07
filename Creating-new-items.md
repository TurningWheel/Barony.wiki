
* Incrememnt NUMITEMS in items.hpp and add your items to the end of the ItemType list.
```
<index -- i.e. 3D model ID> 
<fpindex -- i.e. first person 3D model ID>
<number of variations -- should equal the number of models it can alternate between as well as the number of images you specify>
<item category>
<weight>
<value>
<image 1>
<image 2>
...
<image n where n = number of variations>
```
* Add item to the end of items.txt and give it appropriate settings:
 ...
* Add the item usage func in item_usage_funcs.cpp if applicable (e.g. potions, scrolls), and declare these functions in items.hpp.
* 
 