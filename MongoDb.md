## Mongo db tips

Create meteor db user per db, mongo command line

    db.createUser({user: "xxx", pwd: "xxx", roles: [{role: "userAdmin", db: "xxx"}]})

