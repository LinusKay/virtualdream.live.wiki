# Site Indexing
All sites will show up on the Virtual Dream home page/index by default, but can be excluded. 

The index.php has an `$excludedDirs` array which controls what is hidden.

```php
$excludedDirs = [
            'advertising', 
            'earnvirtubucks', 
            'webrings',
            'zambonisimulator',
            'rand',
            'help',
            'status',
            'test',
            'winbigcasinosweepstakes-bg9yzw0taxbzdw0',
            'stickers',
            '404',
            'rememberdreamwipe',
            'lonelyboyloserclub',
            'builder',
            'truth',
            'bugsisnotreal',
            'tombfreaks',
            'neocortex1986',
            'laika'
        ];
```
# Site Highlighting
Sites can also be highlighted using the `$newSites` array, which adds a small New! banner next to them. This is particularly handy between major updates.
```php
$newSites = [
            'adrenadine',
            'bugcollector',
            'bigger'
        ];
```