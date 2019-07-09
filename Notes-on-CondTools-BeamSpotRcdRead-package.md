Since release > XXX, it is not possible to read via this package a .db file which has the first payload with a "since" different from 0.
The solution is to clone the .db file and add a "fake" payload with since = 0 to your clone.db file.

how to do it:

`conddb --db file.db edit TAG_NAME`

you will see something like:

```
Since             Insertion Time              Payload
----------------  --------------------------  ----------------------------------------
1406442875650050  2019-07-05 17:52:29.577390  7ca5586e50c627245bc49916b9fe618fc84a18e5
1406442875650051  2019-07-05 17:52:34.701965  ca8b194211164f09669cf0cc7e4053d64c8774ea
1406442875650052  2019-07-05 17:52:40.095133  3f05f7a00ef9ba233335772fb3fcf16ad3a6bd26
1406442875650053  2019-07-05 17:52:45.607341  e0af4f37fa876655170ef4f45fcb736b97b7af88
```

Edit by hand to have (just double the first payload and put since=0)

```
Since             Insertion Time              Payload
----------------  --------------------------  ----------------------------------------
0                 2019-07-05 17:52:29.577390  7ca5586e50c627245bc49916b9fe618fc84a18e5
1406442875650050  2019-07-05 17:52:29.577390  7ca5586e50c627245bc49916b9fe618fc84a18e5
1406442875650051  2019-07-05 17:52:34.701965  ca8b194211164f09669cf0cc7e4053d64c8774ea
1406442875650052  2019-07-05 17:52:40.095133  3f05f7a00ef9ba233335772fb3fcf16ad3a6bd26
1406442875650053  2019-07-05 17:52:45.607341  e0af4f37fa876655170ef4f45fcb736b97b7af88
```

then `ctrl+X`.  
Use this file to dump the values, but **remember to upload the original .db file to conddb!**.

