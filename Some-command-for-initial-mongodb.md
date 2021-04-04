## How to init your mongo cluster (cluster and standard alone) 
You should access to a mongodb container by docker exec command

`docker exec -it baseweb_mongo_1 bash`

When you 're inside the container using command to open mongodb shell:

`mongo`

when the mongo's shell active, you can start intit your mongo instance by using these commands below:

### standard alone
```bash
rs.initiate(
    {
       _id: "rs0",
       version: 1,
       members: [
          { _id: 0, host : "baseweb_mongodb_1:27017" }
       ]
    }
 )
```

### master-slave 
```
rs.initiate( {
   _id : "rs0",
   members: [
      { _id: 0, host: "mongodb:27017" },
      { _id: 1, host: "mongodb1:27017" },
      { _id: 2, host: "mongodb2:27017" }
   ]
})
```
Notice: the "_id" of mongo's replica set have to define in docker-compose configuration file.
_Documentation: 

1. https://docs.mongodb.com/manual/replication/_
2. https://docs.mongodb.com/manual/tutorial/deploy-replica-set/