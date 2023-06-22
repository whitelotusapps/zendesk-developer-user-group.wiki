NOTES: 
- The inspiration, and foundation of the code for this, was obtained from [this article](https://medium.com/@hoshea.r/zendesk-api-user-report-pagination-with-postman-a1f50ad8ad2b) by Hoshea R, written on 2020-01-27. I have made various adaptations to the code, with the primary one being the collection of all of the returned keys from an API request.

- Subsequently, I have [released a Streamlit app](https://github.com/whitelotusapps/postman_json_to_csv) that allows one to copy and paste the final results that are collected in Postman, paste them into the app, select which keys you wish to have exported, and export those keys to a CSV file.

## Postman Setup

1. Create a new folder inside of Postman, and feel free to call it whatever you would like
2. Create a new GET request

```
// We create a constant variable called "jsonDAta" and the value of that variable contains the JSON response from the initial Postman API request.
const jsonData = pm.response.json();

// We check to see if the initial JSON response contains a URL for a subsequent page of results.
// !== null means "not equal", meaning, if the value for the links.next key is not equal to null, then perform the next lines of code.
if(jsonData.links.next !== null){

// If the above condition is true, then this means that there IS a subsequent page of results
// We first set a global variable called "nextRequestUrl", and we set the value of that variable to the URL of the next page of results
pm.globals.set('nextRequestUrl', jsonData.links.next);

// We then tell Postman to set the next API request to "NextRequest", which is a variable that we use within Postman, and it is used in the second API call within the folder.
postman.setNextRequest('NextRequest');

// If the above IF statement is False, and the links.next value IS null, then we tell Postman that there isn't a next request.
} else {

postman.setNextRequest(null);

}

/*
The below two lines of code are examples of how one would capture all of the keys for two different API queries.

1. We set a variable called "body" and the value of that variable are all of the key/value pairs that are returned from the API request
2. The first example is how one would obtain all of the data for all of the ticket fields
3. The second example is how one would obtain all of the data for all of the users
*/

//var body = Object.keys(jsonData.ticket_fields).map(key => ({ [key]: jsonData.ticket_fields[key] }));
var body = Object.keys(jsonData.users).map(key => ({ [key]: jsonData.users[key] }));

// We can uncomment the below line for troubleshooting. The below line will log the value of the "body" variable to the console if we need to take a look at what that value is. Otherwise, we leave it commented out, with the assumption that the body contains the expected values.
//console.log(body)

// We take the body variable and we turn it into a JSON object by using the JSON.stringify function
// We store the JSON object into the "Results" global variable
pm.globals.set('Results', JSON.stringify(body));
```

It is important to note that the **.ticket_fields** and **.users** represent the parent key that is within the JSON response that is returned by Zendesk.

For example, when one executes an API call to this Zendesk endpoint: ```/api/v2/ticket_fields?page[size]=100```

Then the response from the API call looks something like this, and note how "**ticket_fields**" is the parent key:
```
{
    "ticket_fields": [
        {
            "url": "https://d3v-kairosnature.zendesk.com/api/v2/ticket_fields/360041581391.json",
            "id": 360041581391,
            "type": "subject",
            "title": "Subject",
            "raw_title": "Subject",
            "description": "",
            "raw_description": "",
            "position": 1,
            "active": true,
            "required": false,
            "collapsed_for_agents": false,
            "regexp_for_validation": null,
            "title_in_portal": "Subject",
            "raw_title_in_portal": "Subject",
            "visible_in_portal": true,
            "editable_in_portal": true,
            "required_in_portal": true,
            "tag": null,
            "created_at": "2021-03-01T19:12:43Z",
            "updated_at": "2021-03-01T19:12:43Z",
            "removable": false,
            "key": null,
            "agent_description": null
        },
```

And for the Users, the API call would be: ```/api/v2/users?page[size]=100```

With the results looking similar to below, and note how "**users**" is the parent key:
```
{
    "users": [
        {
            "id": 411939142392,
            "url": "https://d3v-kairosnature.zendesk.com/api/v2/users/411939142392.json",
            "name": "Test Account 3",
            "email": "testaccount3@therealzackolinger.com",
            "created_at": "2021-03-01T19:12:31Z",
            "updated_at": "2023-04-19T04:46:02Z",
            "time_zone": "America/Chicago",
            "iana_time_zone": "America/Chicago",
            "phone": "123-456-7890",
            "shared_phone_number": false,
            "photo": null,
            "locale_id": 1,
            "locale": "en-US",
            "organization_id": 361348845551,
            "role": "end-user",
            "verified": true,
            "external_id": null,
            "tags": [],
            "alias": "",
            "active": true,
            "shared": false,
            "shared_agent": false,
            "last_login_at": "2022-04-23T17:00:30Z",
            "two_factor_auth_enabled": false,
            "signature": null,
            "details": "",
            "notes": "",
            "role_type": null,
            "custom_role_id": null,
            "moderator": false,
            "ticket_restriction": "requested",
            "only_private_comments": false,
            "restricted_agent": true,
            "suspended": false,
            "default_group_id": null,
            "report_csv": false,
            "user_fields": {
                "lldata_user_field": null,
                "lv_unread_tickets_data": null,
                "test_user_dropdown": null
            }
        }
```


