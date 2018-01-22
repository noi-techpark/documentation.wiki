# For Linux Mint / Ubuntu / Debian
_Should work on all versions of these Linux distributions._

## Create a new database

Assigned to the user `postgres`:

    sudo -u postgres bash
    createdb new_database

Assigned to any other user:

    createuser my_pguser
    createdb -O my_pguser new_database

## User handling

Change the user password on database xxx for user yyy:

    sudo -u yyy bash
    psql xxx
    \password yyy

## PostgreSQL server service

    service postgresql start
    service postgresql stop
    service postgresql restart
    service postgresql reload
    service postgresql status
