### Mongo DB queries
* Set machine limit for a specific user, e.g., 20 for user "someuser":

```db.users.update({'username' : "someuser"}, {'$set' : {'machine_limit' : 20 }})```