## YouTube Replay
[![Watch the video](https://img.youtube.com/vi/NIEH6rVCp2U/default.jpg)](https://www.youtube.com/watch?v=NIEH6rVCp2U)

![YouTube Video Views](https://img.shields.io/youtube/views/NIEH6rVCp2U?style=social)
![YouTube Video Likes](https://img.shields.io/youtube/likes/NIEH6rVCp2U?style=social)
![YouTube Video Comments](https://img.shields.io/youtube/comments/NIEH6rVCp2U?style=social)

Outline:
- Zack shares his screen and gives some housecleaning tips. [(0:15)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=15)
    - Starting with the basics and some housecleaning.
    - Zendesk podcast, deep dive into Zendesk AI.
    - Great power comes with great responsibility.
    - API keys should be treated as passwords.

- What is an API and how does it work? [(5:00)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=300)
    - What an API is and how it works.
    - How robust API's tie systems together.
    - How to get access to the Zendesk API.
    - Creating an API key.

- What we need to do to get an encoded output. [(9:58)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=598)
    - Generating the base 64 encoded version of the user.
    - Using environment variables in Postman.
    - Store keys for different instances of Zendesk.
    - Add an API key to Postman.

- What’s a Base 64 encoded string? [(16:29)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=989)
    - Getting rid of the API key.
    - The base 64 encoded string is important.
    - Apologizing for not being able to authenticate with Postman.
    - API endpoints in Zendesk.

- How to use Postman to get code examples in other languages. [(21:12)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=1272)
    - JSON object returned from the Zendesk API.
    - Postman provides code examples for the request.
    - Running the JSON response in Postman.
    - How to use the JSON library in Python.

- What are the squirrely brackets? How do they work? [(26:25)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=1585)
    - Squirrely brackets and how they work in JSON.
    - How to loop through groups.
    - Extracting the group and ID from the data.
    - Printing the information to the screen.
    - Extracting information from the API and transforming it.
    - Loading information into the ETL framework.

- The first step you did for encoding is that important when Postman already stores that as a secret? Is it still a good thing to do? [(33:17)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=1997)
    - Open to questions.
    - Encoding base 64 encode for Postman as a secret.
    - Debbie has a way for Nicole and Drew to export chats.
    - Pagination in Postman.

- How to create a ticket in Zendesk. [(38:18)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=2298)
    - Two ways to get information into Zendesk.
    - Content type and authorization for getting information.
    - Creating a ticket in Postman.
    - Using the HTML body to create a ticket.
    - Getting a response from Zendesk support.
    - The benefit of using OAuth tokens.

- A neat trick I use when I want to change authorization for a whole collection. [(46:49)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=2809)
    - Using the auth tab to change authorization for a whole collection.
    - How to access the collection.
    - Running requests individually or as a collection.
    - Learning to encode yourself is valuable.
    - Zendesk postdoc resources and trial and error.
    - Google and Chat GPT for concise information.

- How to use Zendesk to get the list of triggers and all this kind of information. [(54:27)](https://www.youtube.com/watch?v=NIEH6rVCp2U&t=3267)
    - Zendesk is like a relationship database.
    - Troubleshooting and troubleshooting in Zendisk.
    - Monthly cadence of events and events.
    - Pagination and events API.
    - Advice on a better understanding of Postman's functionality.
    - Upcoming community events coming up.

## Transcript
* [2023-05-26 - Zendesk Developer User Group - Developer Tools: Postman - Transcript PDF](https://github.com/whitelotusapps/zendesk-developer-user-group/blob/main/Meetings/2023-05-26%20-%20Developer%20Tools%20-%20Postman/Transcript/Recording%2026%20May%202023%2C%2013_01%20PM%20-%2001_01_56.pdf)
## How-To Base64 Encode Your Zendesk API Token

### Windows

**ENCODE:**

```
[Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("<ZENDESK ADMIN USER ACCOUNT EMAIL ADDRESS>/token:<ZENDESK API KEY>"))
```

**DECODE:**

```
[System.Text.Encoding]::ASCII.GetString([System.Convert]::FromBase64String("<BASE64 ENCODED STRING>"))
```

### MacOS

**ENCODE:**

```
echo -n '<ZENDESK ADMIN USER ACCOUNT EMAIL ADDRESS>/token:<ZENDESK API KEY>' | base64
```

**DECODE:**

```
base64 --decode <BASE64 ENCODED STRING>
```

## Useful Links

- [Epoch Time Converter](https://www.epochconverter.com/)

## Postman Links

- [Setting the Password in Postman for the whole collection](https://developer.zendesk.com/documentation/api-basics/working-with-the-zendesk-apis/exploring-zendesk-apis-with-postman/#:~:text=If%20you're%20using%20basic%20authentication%2C%20enter%20your%20Zendesk%20email,API%20token%20as%20the%20password)
- [Zendesk API Reference](https://developer.zendesk.com/api-reference)

## Zendesk Developer News

- [Zendesk Developer Updates](https://support.zendesk.com/hc/en-us/sections/4405298889242-Developer-updates)
- [Zendesk API Changelog](https://developer.zendesk.com/api-reference/changelog/changelog/)
- [New limits for offset-based pagination](https://support.zendesk.com/hc/en-us/articles/5591904358938)
- [Admins are now able to view and edit personal agent Macros](https://support.zendesk.com/hc/en-us/articles/5473486703514-Announcing-the-Agent-Availability-API-EAP)

## Zendesk Community Events

- [Upcoming Zendesk Community Events](https://usergroups.zendesk.com/zendesk-community-events/)
- [Deep Dive on Zendesk AI](https://usergroups.zendesk.com/events/details/zendesk-zendesk-community-events-presents-deep-dive-on-zendesk-ai/)
- [Deep Dive on Adaptable Agent Workspace](https://usergroups.zendesk.com/events/details/zendesk-zendesk-community-events-presents-deep-dive-on-adaptable-agent-workspace/)
- [Deep Dive on Platform Security & Compliance](https://usergroups.zendesk.com/events/details/zendesk-zendesk-community-events-presents-deep-dive-on-platform-security-compliance/)





