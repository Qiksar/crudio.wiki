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