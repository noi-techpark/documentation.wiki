This page explains how to add users and roles, and to define which data can be seen as open data, and what is closed.

_Please note: Only API methods regarding measurements are restricted. Methods regarding stations and types are considered open-data due to their meta-data character, i.e., `get-station`, `get-station-details`, or `get-data-types` always expose all data._

**Make things open data!**

```
   INSERT INTO bdprules(role_id, station_id, type_id, period) VALUES (
      (SELECT id FROM bdprole WHERE name = 'ROLE_GUEST'),
      (SELECT id FROM station WHERE stationcode = 'station xyz'), 
      null, 
      null
   );
```
... or a more complex example, which makes atmospheric pressure measurements of all meteorological stations open-data...
```
   INSERT INTO bdprules(role_id, station_id, type_id, period) VALUES (
      (SELECT id FROM bdprole WHERE name = 'ROLE_GUEST'),
      (SELECT s.id FROM measurement m, station s, type t 
          WHERE station_id = s.id AND type_id = t.id AND stationtype = 'Meteostation' 
          AND cname = 'atmospheric-pressure'), 
      (SELECT t.id FROM measurement m, station s, type t 
          WHERE station_id = s.id AND type_id = t.id AND stationtype = 'Meteostation' 
          AND cname = 'atmospheric-pressure'), 
      null
   );
```


> `ROLE_GUEST` contains all open-data sources, just add rules for that role and you will open it without the need of authentication through tokens, or username/password.

**How to add a new user?**

    INSERT INTO bdpuser(email, password) VALUES ('this_is_my@ema.il', 'top-S3CR3T');

**How to disable an existing user?**

    UPDATE bdpuser SET enabled = false WHERE email = 'this_is_my@ema.il';

**How to add a new role?**

    INSERT INTO bdprole(name) VALUES ('Role A');
    INSERT INTO bdprole(name, parent_id) 
        VALUES ('Role B', (select id from bdprole where name = 'ROLE_GUEST'));

> Make sure that you define at least parent as `ROLE_GUEST` (which is always present and allows access to all open data sources); `ROLE_ADMIN` is another default, but it sees all data.
>> `Role A` cannot see anything at the moment, whereas `Role B` inherits everything from `ROLE_GUEST`.

**How to combine a role with users?**

    INSERT INTO bdpusers_bdproles(user_id, role_id) VALUES (
        (SELECT id FROM bdpuser WHERE email = 'this_is_my@ema.il'),
        (SELECT id FROM bdprole WHERE name = 'Role A')
    );    

...or, if you know primary keys...

    INSERT INTO bdpusers_bdproles(user_id, role_id) VALUES (2, 3);

**How to define filter rules for a certain role?**
```
   INSERT INTO bdprules(role_id, station_id, type_id, period) VALUES (
      (SELECT id FROM bdprole WHERE name = 'Role A'),
      (SELECT id FROM station WHERE stationcode = 'station xyz'), 
      null, 
      null
   );
```

> This means, `Role A` can see any `(type,period)` combination for `station xyz`.

Rule information:
- If you define new filter rules for parents, all children automatically inherit them.
- `(station, type, period)` is a hierarchical triple, that is, if you open `station` to all (`= NULL`), `type` and `period` are no longer considered.

**How to debug my rules?**

    SELECT * FROM bdppermissions;

> This query, shows you the permissions view, which is a flattened representation of all rules.