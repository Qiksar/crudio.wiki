# Generators 

The basic syntax of a generator is to declare it in the `generators` node of your data model like so:

```json
{
    "generators": [
        {
            "name": "my_generator",
            "values": "guess;which;word;I;will;choose;"
        }
    ]
}
```

...then use the generator to populate the values of data fields in an entity:

```json
"fields": {
	  "my_field": {
		"required": true,
		"generator": "[my_generator]"
	 }
}
```

## Example Generators

| Generator | Description |
|---|---|
|word1;word2| selects a random value from a semicolon separated list
|my text written on [date] by [User.firstname] [User.lastname]| form text snippets and embed generated values
|1>10| creates a number from 1 to 10
|!connect_entity.field| adopts a value provided by a related entity, such as a company.name, which can be used in an employee email address
|!~connect_entity.field| adopt a value provided by a related entity, remove all spaces and convert to lower case
|?fieldName| choose a generator based on a field value, for example: '[?Device.DeviceType.name]'



### Generating Dates
Here is a quick and easy way to create dates. 
TODO: We actually need to improve date creation though.

```json
		"day": "1>28",
		"month": "1>12",
		"year": "1970>2021",
```

The generators above create a random day, month and year ranging from the low number to the high number, i.e. "low>high"
This is great, but not awesome. We want to avoid creating a date for 31st of February, which is why our day generator is "1>28"

### Generating Technical Data

See how the generators below all interconnect to create ranges of IP Addresses and MAX addresses.

It all a simple question of how do you create a little snippet of information, that looks sensible, and then use snippets to build more complex types of data.

```json
    "positive_byte": "1>255",
    "byte": "0>255",
    "hex_digit": "0;1;2;3;4;5;6;7;8;9;A;B;C;D;E;F;",
    "hex": "[hex_digit][hex_digit]",
    "mac_address": "[hex]:[hex]:[hex]:[hex]:[hex]:[hex]",
    "ipaddress": "[positive_byte].[byte].[byte].[byte]",
    "ipv6address": "[hex][hex]:[hex][hex]:[hex][hex]:[hex][hex]:[hex][hex]:[hex][hex]:[hex][hex]:[hex][hex]",
```

### Using Lookup and Cleanup

Consider the following generator
```
		"user_email": "[!~firstname].[!~lastname]@[!~Organisation.name].com",
```

Get the firstname field from the current record then make it lower case and remove any spaces `[!~firstname]`
Same for lastname `[!~lastname]`

Next, get the name field from the Organisation, which is connected to the current record, and remove spaces and make it lowercase `[!~Organisation.name]`

This is really powerful, because now when we generate users, their emails can look like they below to the organisation which they are connected to. 

All we have to do is use the `[user_email]` generator like this:

```json
    "User": {
        "count": 0,
        "inherits": "Person",
        "email": {
            "unique": true,
            "generator": "[user_email]"
        },
        "relationships": [
            {
                "type": "one",
                "to": "Organisation"
            },
            {
                "type": "one",
                "to": "OrganisationDepartment"
            },
            {
                "type": "one",
                "to": "OrganisationRole"
            }
        ]
    }
```

### Detailed Example - Creating a User Email Address

We say that Crudio creates great looking data. Here is why...

In the below example of `User` we see the `email` field using the `[user_email]` generator. Most data generation tools might create a 'randomtext@email.com'.

If you read into the example repo, you will see this:

```
{
        "name": "user_email",
        "values": "[!~firstname].[!~lastname]@[!~Organisation.name].com"
},
```

The `User` will have its own randomly generated `firstname` and `lastname`, so the email address will use that exact name, and the organisation that the user is connected to, in order to create the perfect email address. So when we look at users and their emails, they will all make sense. It is so much easier to test and explain issues, or demonstrate your prototype to people, when the data just looks this great!
