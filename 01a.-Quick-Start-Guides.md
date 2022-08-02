# Build a Rich Demo From Github

There are two ways to explore crudio. But you need to be sure you have Docker running.

The first is to use the `wget` command shown below. If you have Docker running, this simple command does everything required to build a demo environment, which you can use to explore Crudio further.

The second is to use the CLI, which is explained step by step further down this document.

Also, if you want to remove the demo environment, instructions on how to do so are also provided lower down.

## Execute the initialisation Script from Github

These instructions will help you to build a completely functional demo, with quite a complex data model, so you can explore specific things that Crudio does in terms of creating and connecting database rows in relationships.

Ensure `docker` is installed, and then run this command to run a complete demonstration environment which includes, Postgres and Hasura GraphQL, where the database is populated with great looking data, and Hasura is ready, with two simple clicks (track tables and track relationships). There are even some example GraphQL queries below:

```
wget -O - https://raw.githubusercontent.com/qiksar/crudio/main/tools/init.sh | bash
```

- Fetches the initialisation script from Github and executes it
- The initialisation script uses a docker-compose file to build Postgres and Hasura docker containers
- Crudio then populates the database with awesome test data like organisations, departments, roles and users, IoT devices and their related data logs

Once the script has executed, browse to [Hasura Console](http://localhost:6789) and select the `DATA` tab and click the buttons to track all tables and then, track all relationships.

In less than 2 minutes you have created a database filled with rich demonstration data that could be used by your new prototype application.

By setting up tracking in Hasura, you have instantly gained a data management API to help you read and maintain the data.

You now have a prototype database to beging your next rapid prototyping project, and so far, you haven't had to write one line of code!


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
