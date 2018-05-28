
# Part 2 - Geobank Database Guidelines

Refer to the document Part 1 - Geobank Platform Guidelines for a general
introduction to the scope of the present guidelines.

Information about PostgreSQL versions, PostgreSQL extensions and how to access
PostgreSQL from Java or JavaScript (for developers that contribute code that
just uses an existing database) are explained in the document Part 1 as well.

The present Part 2 clarifies database design criteria for developers who
contribute their own database designs to the Geobank platform.  


## Database design methodology

The Geobank team is generally agnostic about database design and acknowledges
the existence of different design and development methodologies.

Specifically, the following methodologies are well known and acceptable:

 1. Relational Model.

    The data schema is implemented using normalized relations with standard
    SQL concepts (schemas, tables, columns and keys). The `CREATE` statements
    are written by the developer.

 2. Object-Relational Mapping (ORM).

    The underlying data schema is based on the relation modal, but the
    `CREATE` statements are generate by an ORM framework that automatically
    maps entities to relations.

 3. Semi-structured Data.

    Entities are stored in a semi-structured format. For the Geobank the 
    preferred format is JSON.
   
    Specifically, the recommended design is to map each entity to its own
    table. The table should have at least two columns: one traditional ID
    column and one JSON data column. The (simple) `CREATE` statements are
    written by the developer.

    The JSON data column must use the PostgreSQL native data type `jsonb`
    (binary stored JSON) (01).

PostgreSQL supports all three methodologies well. It is also possible to have a
hybrid design mixing 1 and 3.

A developer contributing a database design to Geobank must provide the data
definition language (DDL), a.k.a. "schema files" containing the `CREATE`
statements.

Like all source code files, the "schema files" must be commented in-line and
accompanied by additional, higher level documentation.

Besides source code file comments, database objects must also be commented
with the SQL `comment` command (see example below).

Updates must be provided in the form of `ALTER` statements, so the
modifications can be easily applied to existing databases.

All database designs should contain a version table, where the version is
stored (and updated with each update).

The Geobank team likes to stress this point: do not just commit database
schema dumps, but rather treat SQL-DDL files as source code and cleanly
distinguish the initial creation and later updates.

Here is an example of a DDL source file `foo.sql`:

```
-- foo.sql
-- a document with appendices
--
-- changelog:
-- version 1.0
--
-- copyright, author etc.

create sequence foo_seq;

create table doc (
    id      int default nextval('foo_seq'),
    title   text not null,
    body    text,
    primary key(id)
);

comment on table doc is 'stores foo documents';

create table appendix (
    id      int default nextval('foo_seq'),
    section char(1) not null,
    body    text,
    doc_id  int not null,
    primary key(id),
    foreign key (doc_id) references doc(id)
);
 
comment on table appendix is 'stores appendices to foo documents';

create table foo_version (
    version varchar not null
);

insert into foo_version values ('1.0');
```

And here is an update to `foo.sql` 2.0:

```
-- foo.sql
-- a document with appendices
--
-- changelog:
-- version 2.0 - added a field
-- version 1.0
--
-- copyright, author etc.

BEGIN;

alter table doc add column publication_date date default current_date;

update foo_version set version = '2.0';

COMMIT;
```

The explicit transaction (`BEGIN` - `COMMIT`) will make sure the DDL update is
applied cleanly or not at all. Note that DDL statements in PostgreSQL are
transactional.

If methodology 2 (ORM) is chosen, the contributor should provide whatever the 
cleanest DDL output the framework provides.
 
Contributors can expect their database design to be stored into a schema whose
name is determined by the Geobank team and executed as a non-privileged user
account that has the given schema in its default `search_path` (02).

Unless there is a specific reason, contributed designs must use only a single
schema without using its explicit name as that will be determined by the
`search_path`.

Contributors are invited to make good use of standard database features,
such as, but not limited to:

 - sequences
 - primary and foreign keys
 - unique constraints
 - check constraints
 - not null constraints
 - default values
 - views


## Stored procedures and functions, foreign data wrappers

The Geobank team would like to avoid stored procedures and functions as far as
reasonable. Business logic should be implemented in the middle tier, not in the
database system.

Hence the general rule is that database designs submitted to Geobank must not
contain business logic operations.

However, (small) utility procedures and functions, especially with respect to
triggers are allowed. When used, these procedures and functions must be written in
PL/PgSQL (03). No other server-side language, not even the trusted ones, are allowed
(nor can they be expected to be available).

An example of such an allowed instance of a procedure would be an audit trigger
that logs modification to table A into a log stored in table B.

Foreign data wrappers (SQL/MED) (04) must not be used.


## Indices and Partioning

The submitted database designs must include creation of indices on tables.

Of course, the Geobank team will monitor database performance and might be
able to add indices at a later time. However, not anticipating obvious 
index candidates is considered a bug.

The database design contributor knows best what tables and what columns will
benefit from indices, when the number of records grows.

In particular, if methodology 3 (JSON) is chosen, PostgreSQL provides
specialized multi-dimensional indices of type GIN to index the `jsonb`
data type (05).

If the contributor anticipates designs with large tables (say more than
100M records or more than 5 GB on disk) and expects queries needing to
sequentially scan those tables, declarative partitioning might be a good idea. 
The contributor must then contact the Geobank team to agree on a declarative
partitioning scheme in advance.


## Encoding, collation and localization

All Geobank PostgreSQL databases use the UTF8 character encoding as default
encoding and this must not be overridden by a database design contributor.

The Geobank team wishes to avoid any character encoding issues by using
UTf8 for everything.

The default collation is "en_US". For PostgreSQL running on Linux this
collation already behaves reasonably for German and Italian:

```
# select * from t order by s collate "en_US";
 s 
---
 A
 À
 Ä
 B
(4 rows)
```

So there likely is'n much need to apply other collations. A contributor
is free to do so, however. A custom collation such as "de_DE" or "it_IT"
can be applied either at the DDL level or the query level (06).

Again, the behaviour is essentially already correct for "en_US", so 
this is really not necessary.

A database design must not use the `money` type. Amounts must be stored
in fields of type `numeric` and the currency must be stored separately.

One important aspect is dates and timestamps.

Since the Geobank applications span multiple regions and time zones, it is very
important to be precise about date and time formats and time zone information.

Dates must be stored in the appropriate `date` data type. Dates stored in this
data type will be automatically converted into the client native format when
queried. Never store dates as text because this creates ambiguity (mm-dd-yyyy
vs dd-mm-yyyy for example).

The same is true for timestamps that must be stored in the appropriate
`timestamp` data type. Besides avoiding format ambiguities, the `timestamp`
data type also holds a time zone.

Here ist the output of two queries executed almost at the same time on two
PostgreSQL servers running in different time zones.

This is UTC (no daylight saving):

```
# select now();
              now              
-------------------------------
 2018-05-28 00:28:25.963945+00
(1 row)
```

And this is CET (with daylight saving), 2 hours ahead o UTC:

```
# select now();
              now              
-------------------------------
 2018-05-28 02:28:27.121242+02
(1 row)
```

One can see that these two queries were executed (almost) at the same time
thanks to the time zone information (+00 vs. +02). Without time zone information
it would look like there is a 2 hours interval between the two time stamps.

PostgreSQL has also a `timestamp without time zone` data type. This data type
must not be used as it does not store the vital time zone information.

Note again:  when using the `date` and `timestamp` data types there is
no format issue at all, as the PostgreSQL client libraries automatically
convert from and to the client native format. For example a Java `Date`
object is automatically converted to an SQL `date` value.

Sometimes developers need to convert to and from text. In case a contributing
developer wishes to do this using PostgreSQL functions, the correct functions
to use are `do_date()` and `to_char()` (07).

For example:

```
-- insert into date field d converting from German text:
# insert into dates (d) values (to_date('28.5.2018', 'DD.MM.YYYY'));

-- select date field d and convert to German text:
# select to_char(d, 'DD.MM.YYYY') from dates;
  to_char   
------------
 28.05.2018
(1 row)

```

Sometime timestamps are stored as numbers, the so called Unix time stamp (08).

This is also acceptable, as the Unix time stamp is unambiguous (it always follows UTC).

For JSON data, contributors must make sure textual representation of dates and 
timestamps follow ISO_8601 (09). Examples:

 * `"ts":"2018-05-28T00:54:28.025Z"`
 * `"d":"2018-05-28"`

PostgreSQL accepts these strings as inputs for `timestamp` and `date` types even
as text (there is an implicit type cast).

Also note JavaScript has a Date.prototype.toISOString() method.


## Document Changelog:

* 2018-05-28 version 1.0-beta


## Links

 *  (01) https://www.postgresql.org/docs/10/static/datatype-json.html#JSON-DOC-DESIGN
 *  (02) https://www.postgresql.org/docs/10/static/ddl-schemas.html#DDL-SCHEMAS-PATH
 *  (03) https://www.postgresql.org/docs/10/static/plpgsql.html
 *  (04) https://www.postgresql.org/docs/10/static/sql-createforeigndatawrapper.html
 *  (05) https://www.postgresql.org/docs/10/static/datatype-json.html#JSON-INDEXING
 *  (06) https://www.postgresql.org/docs/10/static/collation.html
 *  (07) https://www.postgresql.org/docs/10/static/functions-formatting.html
 *  (08) https://en.wikipedia.org/wiki/Unix_time
 *  (09) https://en.wikipedia.org/wiki/ISO_8601

