YouTube keyword search provides several operators that you can use you filter and refine results.

| Operator | Example |
| :---: | :--- |
| OR `\|` | `cat\|kitten\|kitty\|maine coon` <br> `cat OR kitten OR kitty OR "maine coon"` |
| Exact match `""` | `"a specific phrase of words"` |
| Exclude `-` | `cat -birman` |
| Number/Dollar (range) | `$100` <br> `$100..$500` A dollar amount between the two values <br> `100..500` A number between the two values |
| Title contains `intitle:` | `cat intitle:test` |
| Title contains all `allintitle:` | `allintitle:cat test` |
| Description contains `description:` | `cat description:test` |
| Date (range) <br> `before:yyyy-MM-dd` `after:yyyy-MM-dd` | `cat before:2017-01-01` <br> `cat after:2018-01-01 before:2018-01-31` |

There are potentially other operators but they don't seem useful or don't appear to work anymore. For example:

- The `+` operator doesn't seem to do anything
- Feature filters don't seem to work anymore `, live`, `, hdr`, `, last hour`, `, channel`, etc.
- The `()` operator doesn't seem immediately useful. The result is the same whether or not you use them with OR `|` queries.