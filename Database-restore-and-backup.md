This is a tour of how to contribute to the dnd application.

First, get your docker-compose going, read the [setup guide](https://github.com/MichaelAng/dnd-char-gen/wiki/Setup).

Next, let's connect to the `db` container and see what's in there:

```
# in the project root
docker exec -it db mongo

... lots of output

> show dbs
local  0.078GB
```

No databases. Let's restore a copy. We git track a backup of the database in the `db/dump/` folder. Let's look at it's folder structure. There's a folder named after the database, "dnd", and some files for each collection.

```
db/dump
└── dnd
    ├── secrets.bson
    ├── secrets.metadata.json
    └── system.indexes.bson
```

Then, the first thing you can do is restore the database, by running the `restore-db` container.
```
# in the project root
docker-compose run --rm restore-db
Restoring a backup of mongodb

... lots of output

Done
```

Now let's look inside the database again:

```
docker exec -it db mongo

... lots of output

> show dbs
dnd    0.078GB
local  0.078GB
> use dnd
switched to db dnd
> db.secrets.count()
1
```

Now we have the database restored, and can use the records inside of it.