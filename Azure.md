# Cosmos

## Index

A notable difference between MongoDB and Azure CosmosDB is how indexation works. One issue we saw when deploying to Azure is that any field we want to sort on as to be declared in the settings of the CosmosDB collection.

For record collection, it is recommended to add the wildcard `$**` to the indexes.

For any other collection, it is required to add just the indexes corresponding to the fields the front might require to sort on.