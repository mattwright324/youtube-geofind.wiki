YouTube keyword search provides several operators that you can use to filter and refine results. These can be useful both when searching YouTube normally and when using [YouTube Geofind](https://mattw.io/youtube-geofind/location).

You can mix most of these together with varying degrees of success. Some work best when sorting results by date, some work all the time, and sometimes results that don't seem to match the query still come back.

| Operator | Example |
| :---: | :--- |
| OR `\|` | `cat\|kitten\|kitty\|"maine coon"` <br> `cat OR kitten OR kitty OR "maine coon"` |
| Exact match `""` | `"a specific phrase of words"` |
| Exclude `-` | `cat -birman` <br> `cat -birman -persian` multiple exclusions <br> `cat -"maine coon"` exclude phrase |
| Number/Dollar (range) `#..#` | `$100` <br> `$100..$500` A dollar amount between the two values <br> `1990..2001` A number between the two values |
| Title contains `intitle:` | `cat intitle:test` |
| Title contains all `allintitle:` | `allintitle: cat test` <br> `allintitle: cat 2000..2020` |
| Description contains `description:` | `cat description:test` |
| Date (range) <br> `before:yyyy-MM-dd` `after:yyyy-MM-dd` | `cat before:2017-01-01` <br> `cat after:2018-01-01 before:2018-01-31` |

There are potentially other operators but they don't seem useful or don't appear to work anymore. For example:

- The `+` operator doesn't seem to do anything
- The `()` operator doesn't seem immediately useful. The result is the same whether or not you use them with OR `|` queries.
- Comma feature filters don't seem to work anymore `, live`, `, hdr`, `, last hour`, `, channel`, etc. even though they are mentioned in other search operator guides. Some appear to work at first but I believe its just adding that as a keyword instead of using it as a special filter.

## Examples

Some examples combining operators that can be cool.

- Untitled videos `allintitle: DSC 0..9999` [Search](https://www.youtube.com/results?search_query=allintitle%3A+DSC+0..9999&sp=CAI%253D)
- Untitled videos `allintitle: IMG 0..9999` [Search](https://www.youtube.com/results?search_query=allintitle%3A+IMG+0..9999&sp=CAI%253D)
- Untitled videos `allintitle: 20000101..20303131 vid|mp4|mov|mkv|win` [Search](https://www.youtube.com/results?search_query=allintitle%3A+20000101..20303131+vid%7Cmp4%7Cmov%7Cmkv%7Cwin&sp=CAI%253D)
- Videos likely titled with a date `allintitle: 1990..2022 1..31 jan|mar|apr|may|jun|jul|aug|sep|oct|nov|dec` [Search](https://www.youtube.com/results?search_query=allintitle%3A+1990..2022+1..31+jan%7Cmar%7Capr%7Cmay%7Cjun%7Cjul%7Caug%7Csep%7Coct%7Cnov%7Cdec)