# Using the CLI - Initialise a New Project

The steps below describe how to perform each step of the Crudio project setup. However, there is also now a more convenient way, which is:

```
npx -y @qiksar/crudio@latest -v -p crudio_test
cd crudio_test
chmod u+rwx *.sh
./go.sh
```

...and to stop and remove the docker containers...

```
./stop.sh
```

## Using NPX - Initialise a new Crudio Project Folder
```
npx -y @qiksar/crudio@latest -v -p crudio_test
cd crudio_test
```

## Build the Docker Containers

**NOTE:** You may want to ensure the port numbers specified in the docker-compose file don't clash with any of your active containers

```
docker-compose up -d
```

## Using NPX - Build and populate the data
```
npx -y @qiksar/crudio@latest -v -w -r repo/repo.json 
```

Browse to [Hasura Console](http://localhost:6789) (or whatever port you have used), to see the new database through Hasura GraphQL.

Refer to the example GraphQL queries above for next steps.

# Crudio CLI - Command Line Arguments

You can run Crudio without having to install anything specfic. 

You will just need `docker` and `docker-compose` in order to create the Postgres database and Hasura containers.

Example:

Build a database from the `repo.json` data model, and include all of the entities from the iot data model.


```
npx -y @qiksar/crudio@latest -v -w -r repo/repo.json -i repo/iot.json

# Note: this assumes you have either cloned the Github repository, or you have previously run the init script...
wget -O - https://raw.githubusercontent.com/qiksar/crudio/main/tools/init.sh | bash
```

```
CLI Options:

-V                                Get version of CLI          

-v, --verbose                     Enable verbose logging
  Default value: false

-e, --hasuraEndpoint <endpoint>   GraphQL endpoint
  Default value: http://localhost:6789")

-a, --hasuraAdminSecret <secret>  Secret to access administrative privileges
  Default value: crudio

-k, --idField <idfield>           Default name for primary key column
  Default value: id

-w, --wipe                        Drop all tables in the schema if they already exist
  Default value: true

-s, --schema <schema>             Place tables in the nominated schema
  Default value: crudio

-r, --repo <repo_file>            Repository definition file (JSON)
  Note: Must be a JSON format file

-i, --include <include_file>      Merge an additional repository definition (OPTIONAL)
  Note: Must be a JSON format file

-d, --diagram <output_file>       Output Mermaid diagram of the data model
```