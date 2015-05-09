## Mongo db tips

Create mongodb admin user

    db.createUser({user: "admin", pwd: "admin", roles: [{role: "userAdminAnyDatabase", db: "admin"}]});

Create mongodb user per db, mongo command line

    db.createUser({user: "xxx", pwd: "xxx", roles: [{role: "userAdmin", db: "xxx"}]})

