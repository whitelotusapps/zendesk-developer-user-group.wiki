This walkthrough assumes that you are already familiar with how to create and successfully execute an API request in Postman. If you need assistance with that, you may find the [resources available from our previous meeting](https://github.com/whitelotusapps/zendesk-developer-user-group/wiki/2023-05-26-Zendesk-Developer-User-Group-Developer-Tools-Postman) helpful.

NOTES: 
- The inspiration, and foundation of the code for this, was obtained from [this article](https://medium.com/@hoshea.r/zendesk-api-user-report-pagination-with-postman-a1f50ad8ad2b) by Hoshea R, written on 2020-01-27. I have made various adaptations to the code, with the primary one being the collection of all of the returned keys from an API request.

- Subsequently, I have [released a Streamlit app](https://github.com/whitelotusapps/postman_json_to_csv) that allows one to copy and paste the final results that are collected in Postman, paste them into the app, select which keys you wish to have exported, and export those keys to a CSV file.

***

## Postman Setup

1. Create a new folder inside of Postman, and feel free to call it whatever you would like
2. Create a new GET request for the API endpoint you wish to pull data from
    - Feel free to call this request whatever you would like. In my example, I named my request "Initial Request"

3. On the request you just created, click on the "**Pre-request Script**" tab
    - Type in ```pm.globals.clear();``` into the body of the "Pre-request Script" tab (see below)

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/01%20-%202023-06-23%20-%20Postman%20Setup%20-%20Initial%20Request%20-%20Pre-Request%20Script.png)

4. Next, click on the "**Tests**" tab, and copy and paste the entire below code block in to the body of the "**Tests**" tab

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/02%20-%202023-06-23%20-%20Postman%20Setup%20-%20Initial%20Request%20-%20Tests.png)

    Code block for the "**Tests**" tab:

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
	4. Notice the difference between the two lines: jsonData.ticket_fields vs jsonData.users
	*/

	//var body = Object.keys(jsonData.ticket_fields).map(key => ({ [key]: jsonData.ticket_fields[key] }));
	var body = Object.keys(jsonData.users).map(key => ({ [key]: jsonData.users[key] }));

	// We can uncomment the below line for troubleshooting. The below line will log the value of the "body" variable to the console if we need to take a look at what that value is. Otherwise, we leave it commented out, with the assumption that the body contains the expected values.
	//console.log(body)

	// We take the body variable and we turn it into a JSON object by using the JSON.stringify function
	// We store the JSON object into the "Results" global variable
	pm.globals.set('Results', JSON.stringify(body));
	```
5. Click the **Save** button in the upper right hand corner for this request:

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/03%20-%202023-06-23%20-%20Postman%20Setup%20-%20Initial%20Request%20-%20Save%20Button.png)

6. In your folder, create another GET request; this new request has specific requirements:
   - Name this request: "**NextRequest**"
      - Without the quotes
   - The URL for this GET request must also be: **{{nextRequestUrl}}**
   - See the screenshot below:

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/04%20-%202023-06-23%20-%20Postman%20Setup%20-%20NextRequest%20-%20Name%20and%20URL.png)

7. Next, click on the "**Tests**" tab, and copy and paste the entire below code block in to the body of the "**Tests**" tab

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/05%20-%202023-06-23%20-%20Postman%20Setup%20-%20NextRequest%20-%20Tests.png)    

    Code block for the "**Tests**" tab:


	```
	// We create a constant variable called "jsonDAta" and the value of that variable contains the JSON response from the initial Postman API request.
	const jsonData = pm.response.json();

	// We check to see if the initial JSON response contains a URL for a subsequent page of results.
	// !== null means "not equal", meaning, if the value for the links.next key is not equal to null, then perform the next lines of code.
	if(jsonData.links.next !== null){

	// If the above condition is true, then this means that there IS a subsequent page of results
	// We first set a global variable called "nextRequestUrl", and we set the value of that variable to the URL of the next page of results
	pm.globals.set('nextRequestUrl', jsonData.links.next);

	// The below line is used to create a pause between API requests. This may be neccessary if API rate limits are a concern.
	// The time is measured in milliseconds
	// setTimeout(function(){}, 1500);

	// We then tell Postman to set the next API request to "NextRequest", which is a variable that we use within Postman, and it is used in the second API call within the folder.
	postman.setNextRequest('NextRequest');

	// If the above IF statement is False, and the links.next value IS null, then we tell Postman that there isn't a next request.
	} else {

	postman.setNextRequest(null);

	console.log(pm.globals.get('Results'));

	}

	/*
	The below two lines of code are examples of how one would capture all of the keys for two different API queries.

	1. We set a variable called "body" and the value of that variable are all of the key/value pairs that are returned from the API request
	2. The first example is how one would obtain all of the data for all of the ticket fields
	3. The second example is how one would obtain all of the data for all of the users
	4. Notice the difference between the two lines: jsonData.ticket_fields vs jsonData.users
	*/

	//var body = Object.keys(jsonData.ticket_fields).map(key => ({ [key]: jsonData.ticket_fields[key] }));
	var body = Object.keys(jsonData.users).map(key => ({ [key]: jsonData.users[key] }));

	// We can uncomment the below line for troubleshooting. The below line will log the value of the "body" variable to the console if we need to take a look at what that value is. Otherwise, we leave it commented out, with the assumption that the body contains the expected values.
	//console.log(body)

	//We create a variable called "results" and we store the contents from the global variable called "Results". 
	//The global variable "Results" is what was populated from the initial request.
	var results = JSON.parse(pm.globals.get('Results'))

	// We take the results from the initial request, and we concate the results from this request (which is the NextRequest)
	results = results.concat(body);

	// We take the concatenated results variable and we turn it into a JSON object by using the JSON.stringify function
	// We store the JSON object into the "Results" global variable
	// This is how we "add to" the global Results variable, which is read in, and appended to, each time the NextRequest API request is executed
	pm.globals.set('Results', JSON.stringify(results));
	```

8. Click the **Save** button in the upper right hand corner for this request:

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/06%20-%202023-06-23%20-%20Postman%20Setup%20-%20NextRequest%20-%20Save%20Button.png)


***
## Clearing the Postman Console
We're almost ready to run the folder! Before we run the folder, we are going to clear the Postman Console so that it is free of any clutter. This makes it easier to identify the data that we are interested in.

1. Click on **Menu** button inside of Postman
2. Go to **View**, and then select "**Show Postman Console**"

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/11%20-%202023-06-23%20-%20Run%20Folder%20-%20Show%20Postman%20Console.png)

3. If your console has data in it, click the "**Clear**" button in the upper right hand corner

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/12%20-%202023-06-23%20-%20Run%20Folder%20-%20Console%20with%20Data%20In%20It.png)

4. Once your Postman Console is clear, it should look like this

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/13%20-%202023-06-23%20-%20Run%20Folder%20-%20Console%20without%20Data%20In%20It.png)

5. Keep the Postman Console window open, it will make it easier to access later when we need it.
 
6. Now that your Postman Console is clear, you are ready to run your requests

## Running the Folder

1. Right click on the folder you created. In this example, it is the "**Pagination - Test**" folder.
2. Click on the "**Run Folder**" option

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/07%20-%202023-06-23%20-%20Postman%20Setup%20-%20Run%20Folder.png)

3. Ensure that your settings match the ones below
    - Specifically ensure that you check the box for "**Persist responses for a session**"

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/08%20-%202023-06-23%20-%20Postman%20Setup%20-%20Run%20Settings.png)

4. Click the orange Run button, in this example it is "**Run Zendesk**"

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/09%20-%202023-06-23%20-%20Postman%20Setup%20-%20Run%20Button.png)

5. You should start to see a screen like the one below, where results are appearing

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/10%20-%202023-06-23%20-%20Postman%20Setup%20-%20Run%20Results.png)

6. Once the run has completed, you can open the Postman Console to obtain the final results.
    - The final results should be the last large block of data at the end of the console.
    - Double click on that large block of data to select all of it
    - Right click on the highlighted block, and then select "**Copy**"

    ![](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-06-23%20-%20Developer%20Tools%20-%20Postman%20-%20Pagination/14%20-%202023-06-23%20-%20Run%20Folder%20-%20Console%20-%20Copy%20Result%20Data.png)

7. Now that you have this data block copied into your clipboard, you are ready to paste it into the "[Postman JSON to CSV](https://github.com/whitelotusapps/postman_json_to_csv)" app.


***

## Educational Notes:
It is important to note that the jsonData.**ticket_fields** and jsonData.**users** represent the parent key that is within the JSON response that is returned by Zendesk. The same is true reading the jsonData.**links.next** - when we are checking to see if there is another page of results.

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
            "email": "testaccount3@example.org",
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

Lastly, for jsonData.**links.next**, see the below example JSON response from a Postman API request. 

Notice how "**links**" is at the same "level" as "**users**". This is why we can access these data elements in these ways: jsonData.**users** and jsonData.**links.next**.

```
{
    "users": [
        {
            "id": 411939142392,
            "url": "https://d3v-kairosnature.zendesk.com/api/v2/users/411939142392.json",
            "name": "Test Account 3",
            "email": "testaccount3@example.org",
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
        },
		... many more user objects ...
    ],
    "meta": {
        "has_more": true,
        "after_cursor": "eyJvIjoiaWQiLCJ2IjoiYVkzYkFqTnVEd0FBIn0=",
        "before_cursor": "eyJvIjoiaWQiLCJ2IjoiYWZoNmZPbGZBQUFBIn0="
    },
    "links": {
        "prev": "https://d3v-kairosnature.zendesk.com/api/v2/users?page%5Bbefore%5D=eyJvIjoiaWQiLCJ2IjoiYWZoNmZPbGZBQUFBIn0%3D&page%5Bsize%5D=100",
        "next": "https://d3v-kairosnature.zendesk.com/api/v2/users?page%5Bafter%5D=eyJvIjoiaWQiLCJ2IjoiYVkzYkFqTnVEd0FBIn0%3D&page%5Bsize%5D=100"
    }
}
```

***


