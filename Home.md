<table>
  <tr>
    <td> <img src="https://user-images.githubusercontent.com/45703746/182263014-7a817506-4c50-4418-8d77-06ccb61a6438.png"></td>
    <td><h1>Crudio<h1><h4>Prototype Faster</h4></td>
   </tr> 
</table>

# Welcome to Crudio!

## What is Crudio?
Crudio enables you to rapidly create a database and fill it with great looking test data by creating a data model in JSON, which describes the tables you want, how they are related and the data they should contain.

Each time you modify your data model, run Crudio, and a completely new database will be built with new data. It is the perfect way to create databases for unit tests, especially where you need a large amount of data. 

## Why use Crudio?
When you need to build a prototype app or service that involves a database, you have so many hoops to go through before you can write your first line of code. 
* create a database environment
* install tools to manage the database
* describe your data model
* implement your data model
* and then create a lot of test data for different test cases

That can take hours, or even days!

Crudio lets you prototype faster, because the data model that you create describes the tables you want, like organisations, employees, roles and departments, and then provides a way of filling those tables with randomly created data that actually looks like you typed it in.

## Learn More

When you are ready, and need more information take some time to explore the Crudio WIKI.

## Where to find the code and NPM package

Click here to find the Github project: [Github](https://github.com/Qiksar/crudio)

Click here to find the latest published package: [NPM](https://www.npmjs.com/package/@qiksar/crudio)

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

# Example GraphQL Queries - Hasura Console

Once the Crudio demo environment is running in Docker, browse to [Hasura Console](http://localhost:6789) (or whatever port you have used), to see the new database through Hasura GraphQL.

Go to the `API` tab, and copy, paste and run the following GraphQL queries and you will see that Crudio has built a complete database filled with great looking data:

**`IMPORTANT NOTE:`** When you run the initialisation script, the database schema will be `crudio`, so the example queries below will work as is. 

But if you run the **unit tests**, the schema will be `crudio_test`, so you will have to prefix the tables like so... `crudio_test_Blogs` instead of `crudio_Blogs`

## Get a list of blog posts with their related tags
```graphql
{
  crudio_Blogs {
    article
    BlogTags {
      tagByTag {
        name
      }
    }
  }
}
```

## Get a list of users with their organisations and prove their email addresses match the orgniation they work for
```graphql
{
  crudio_Users{
    firstname
    lastname
    email
    organisationByOrganisation {
      name
    }
  }
}
```

## Get values for IoT devices which measure blood pressure
```graphql
{
  crudio_DeviceReadings(
    where: {
    deviceByDevice: {
      deviceTypeByDevicetype: {
        name: {_eq: "bp"}
       }
      }
    })
  {
   value
  }
}
``` 

## List all users with organisations, department and role
```graphql
{
  crudio_Users {
    firstname
    lastname
    email
    organisationByOrganisation {
      name
    }
    organisationDepartmentByOrganisationdepartment {
      name
    }
    organisationRoleByOrganisationrole {
      name
    }
  }
}
```

## List the CEO and CFO for all organisations
```graphql
{
  CEO:crudio_Users(where: {organisationRoleByOrganisationrole: {name: {_eq: "CEO"}}}) {
    firstname
    lastname
    email
    organisationByOrganisation {
      name
    }
    organisationRoleByOrganisationrole{
      name
    }
  }
  
  CFO:crudio_Users(where: {organisationRoleByOrganisationrole: {name: {_eq: "CFO"}}}) {
    firstname
    lastname
    email
    organisationByOrganisation {
      name
    }
    organisationRoleByOrganisationrole{
      name
    }
  }
}
```

# How to Remove the Crudio Demo Environment

If you want to remove and clean-up the demo environment, follow these simple steps.

Run the following command in the same folder as the `docker-compose.yml` file, and the demonstration Postgres and Hasura containers, and their images, will be removed.

```
docker-compose down --rmi all
```

You can then delete all of the files that were fetched from the Github repository. You may need administrative rights to delete the `dbscripts` folder, which is created by Postgres.
