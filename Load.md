Executing a select query using SQL and acquiring it as an object is called "loading."

Load is an extension method of IDbConnection, and if you want to retrieve all records, you can write it as follows.

```cs
using RedOrb;

// The process of generating the connection class is omitted.
IDbConnection cn = null!;

// NOTE: All items are acquired
var posts = cn.Load<Post>();
```

```sql
SELECT
    t0.post_id AS t0PostId,
    t0.title AS t0Title,
    t0.content AS t0Content,
    t1.blog_id AS t1BlogId,
    t1.url AS t1Url
FROM
    posts AS t0
    INNER JOIN blogs AS t1 ON t0.blog_id = t1.blog_id
```

Please refer to the [Model](https://github.com/mk3008/RedOrb/wiki/Model) page for the model class code.

# Constraints

The constraints of the Load method are as follows

* Columns cannot be restricted.
* You can specify detailed search conditions. If omitted, all items are displayed.
* Join table conditions can be easily specified. If omitted, joins with all parent tables. (Join all tables that are not multiplied by N.)

# Primary key search

Use the model class for the search condition argument. Instantiate the model class and assign the value you want to search to the primary key property. That alone will be searched.

```cs
var blog = cn.Load(new Blog() { BlogId= 1 });
```

```sql
/*
  key0 = 1
*/
SELECT
    t0.blog_id AS t0BlogId,
    t0.url AS t0Url
FROM
    blogs AS t0
WHERE
    t0.blog_id= :key0
```

NOTE: The instances used in the search conditions and the instances output as search results are **not the same**.

# Unique key search

It is almost the same as primary key search.

```cs
var blog = cn.Load(new Blog() { Url = "test" });
```

```sql
/*
  key0 = 'test'
*/
SELECT
    t0.blog_id AS t0BlogId,
    t0.url AS t0Url
FROM
    blogs AS t0
WHERE
    t0.url = :key0
```
