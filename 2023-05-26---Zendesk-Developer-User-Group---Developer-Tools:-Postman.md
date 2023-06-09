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

## Postman Links:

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





