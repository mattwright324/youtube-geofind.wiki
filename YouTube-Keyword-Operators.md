YouTube keyword search provides several operators that you can use to filter and refine results. These can be useful both when searching YouTube normally and when using [YouTube Geofind](https://mattw.io/youtube-geofind/location).

You can mix most of these together with varying degrees of success. Some work best when sorting results by date or relevance, some work all the time, and sometimes results that don't seem to match the query still come back.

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

Also, if searching for something in countries of different language(s), try [translating](https://translate.google.com/) words and phrases of what you are searching for as alternate versions in an OR query.

## General Examples

Some examples combining operators that can be cool.

- Untitled videos `allintitle: DSC 0..9999` [Search](https://www.youtube.com/results?search_query=allintitle%3A+DSC+0..9999&sp=CAI%253D)
- Untitled videos `allintitle: IMG 0..9999` [Search](https://www.youtube.com/results?search_query=allintitle%3A+IMG+0..9999&sp=CAI%253D)
- Untitled videos `allintitle: 20000101..20303131 vid|mp4|mov|mkv|win` [Search](https://www.youtube.com/results?search_query=allintitle%3A+20000101..20303131+vid%7Cmp4%7Cmov%7Cmkv%7Cwin&sp=CAI%253D)
- Videos likely titled with a date `allintitle: 1990..2022 1..31 jan|mar|apr|may|jun|jul|aug|sep|oct|nov|dec -free -movie` [Search](https://www.youtube.com/results?search_query=allintitle%3A+1990..2022+1..31+jan%7Cmar%7Capr%7Cmay%7Cjun%7Cjul%7Caug%7Csep%7Coct%7Cnov%7Cdec+-free+-movie&sp=CAI%253D)

## Geofind Examples

There are several examples available by clicking the `Random topic` button on the keywords input. Aside from those more general ones, listed below are more specific examples of world events.

- [Brisbane Flooding (2022.02.25 - ?)](https://mattw.io/youtube-geofind/location?location=-28.228127251793598,153.0260341&radius=250&keywords=flood%7Cflooding%7Csubmerged&timeframe=custom&start=2022-02-24T05%3A00%3A00.000Z&end=2022-03-05T04%3A59%3A00.000Z&pages=5&doSearch=true)
- Ukraine-Russia Conflict (2022.02.21 - ?)
  - [Donetsk & Luhansk (2022.02.20 ~ 2022.02.22)](https://mattw.io/youtube-geofind/location?location=48.10032752908161,38.27526210937499&radius=185&keywords=donetsk%7Cluhansk%7Cwar%7Cputin%7Cdpr%7Cconflict%7C%D0%94%D0%BE%D0%BD%D0%B5%D1%86%D0%BA%7C%D0%B2%D0%BE%D0%B9%D0%BD%D0%B0%7C%D0%BA%D0%BE%D0%BD%D1%84%D0%BB%D0%B8%D0%BA%D1%82%7C%D0%9B%D1%83%D0%B3%D0%B0%D0%BD%D1%81%D0%BA%7Cdonbass%7C%D0%94%D0%BE%D0%BD%D0%B1%D0%B0%D1%81%D1%81&timeframe=custom&start=2022-02-20T05%3A00%3A00.000Z&end=2022-02-23T04%3A59%3A00.000Z&pages=5&doSearch=true)
  - [Ukraine Invasion (2022.02.23 - ?)](https://mattw.io/youtube-geofind/location?location=49.50506835568926,33.12114640625&radius=310&keywords=%D1%83%D0%B4%D0%B0%D1%80%7C%D0%B2%D0%B7%D1%80%D1%8B%D0%B2%7C%D0%B2%D0%BE%D0%B9%D0%BD%D0%B0%7C%D0%BE%D0%B1%D1%81%D1%82%D1%80%D0%B5%D0%BB%7C%D0%BC%D0%B8%D0%BD%D0%BE%D0%BC%D0%B5%D1%82%7C%D0%B2%D1%82%D0%BE%D1%80%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5%7C%D1%80%D0%B0%D0%BA%D0%B5%D1%82%D0%B0%7C%D0%B1%D0%BE%D0%BC%D0%B1%D0%B0%7C%D0%B2%D0%BE%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9%7C%D1%83%D0%B1%D0%B8%D1%82%7C%D1%82%D0%B0%D0%BD%D0%BA%7C%D0%B2%D0%B5%D1%80%D1%82%D0%BE%D0%BB%D0%B5%D1%82%7C%D0%B2%D0%B8%D0%B1%D1%83%D1%85%7C%D0%B2%D1%96%D0%B9%D0%BD%D0%B0%7C%D0%BE%D0%B1%D1%81%D1%82%D1%80%D1%96%D0%BB%7C%D0%BC%D1%96%D0%BD%D0%BE%D0%BC%D0%B5%D1%82%7C%D0%B2%D1%82%D0%BE%D1%80%D0%B3%D0%BD%D0%B5%D0%BD%D0%BD%D1%8F%7C%D0%B2%D1%96%D0%B9%D1%81%D1%8C%D0%BA%D0%BE%D0%B2%D0%B8%D0%B9%7C%D1%83%D0%B1%D0%B8%D1%82%D0%B8%D0%B9%7C%D0%B2%D0%B5%D1%80%D1%82%D0%BE%D0%BB%D1%96%D1%82&timeframe=custom&start=2022-02-24T03%3A00%3A00.000Z&end=2022-03-25T03%3A59%3A00.000Z&relevanceLanguage=ru&pages=5&doSearch=true)
- [US-Canada Freedom Convoy (2022.01.22 - ?)](https://mattw.io/youtube-geofind/location?location=43.81068714375964,-76.99357981874999&radius=250&keywords=%22freedom%20convoy%22&timeframe=custom&start=2022-01-22T05%3A00%3A00.000Z&end=2022-03-01T04%3A59%3A00.000Z&pages=5&doSearch=true)
- [Jan 6th Capitol Attack (2021.01.06)](https://mattw.io/youtube-geofind/location?location=38.9071923,-77.0368707&radius=5&keywords=%22jan%206th%22%7C%22trump%20rally%22%7Cprotest%7Cseige%7Cviolence%7Cattack%7Criot%7Cguns%7Cinsurrection%7Ccoup&timeframe=custom&start=2021-01-04T05%3A00%3A00.000Z&end=2021-01-11T04%3A59%3A00.000Z&pages=5&doSearch=true)