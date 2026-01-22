# Bitly-Integration-Experience-Cloud (Experience Cloud Demo)

### 🛠️ Technology Stack

[![Salesforce](https://img.shields.io/badge/Salesforce-Experience_Cloud-00A1E0?logo=salesforce)](https://www.salesforce.com/products/experience-cloud/overview/)
[![Apex](https://img.shields.io/badge/Apex-v232.0-FF2D20?logo=salesforce)](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
[![Queueable Apex](https://img.shields.io/badge/Queueable_Apex-✔-4CAF50)](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_interface_queueable.htm)
[![Triggers](https://img.shields.io/badge/Triggers-v1.0-9C27B0)](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers.htm)
[![Named Credentials](https://img.shields.io/badge/Named_Credentials-v1.0-2196F3)](https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/named_credentials.htm)
[![Bitly API](https://img.shields.io/badge/Bitly_API-v4-FF9800?logo=bitly)](https://dev.bitly.com/)
[![JSON](https://img.shields.io/badge/JSON-✔-F44336)](https://www.json.org/json-en.html)
[![Error Logging](https://img.shields.io/badge/Error_Logging-✔-607D8B)](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_debug_log.htm)


## Project Overview

This project is a **Salesforce Experience Cloud integration** that automatically shortens long survey URLs stored on Contact records using the **Bitly API**. Long URLs are often difficult to share, read, or embed. This project ensures that every survey link is instantly replaced with a clean, short Bitly link, providing a seamless user experience for Salesforce users and public Experience Cloud visitors.

### Business Value

**For Salesforce Users:**

* Automatically converts long survey URLs into short, readable links.
* Reduces manual work and ensures consistent URL formatting.

**For Developers:**

* Demonstrates Apex callouts to external APIs (Bitly).
* Shows secure handling of tokens using Named Credentials.
* Provides a practical example of Queueable Apex for bulk-safe processing.

**For Stakeholders & Guests:**

* Allows public Experience Cloud site users to test functionality without needing a Bitly account.

---

## Architecture

The system leverages Salesforce Apex, Triggers, and Experience Cloud to automate URL shortening:

```
┌──────────────────────────────┐
│   Experience Cloud Site       │
│  (Public Testing Interface)  │
└─────────────┬────────────────┘
              │
┌─────────────▼────────────────┐
│   Salesforce Contact Object  │
│  • Survey Link Field         │
└─────────────┬────────────────┘
              │
┌─────────────▼────────────────┐
│  Apex Trigger on Contact     │
│  • Invokes ContactSurveyLinkHandler
└─────────────┬────────────────┘
              │
┌─────────────▼────────────────┐
│ Queueable Apex: BitlyQueueable │
│ • Calls Bitly API              │
│ • Parses JSON response         │
│ • Updates Contact Survey Link  │
└──────────────────────────────┘
```

**Integrations:**

* Bitly API v4
* Named Credentials for secure token storage

---

## Application Flow

1. A user creates or updates a Contact record and enters a long survey URL.
2. A **before-insert/update Apex Trigger** calls the `ContactSurveyLinkHandler` class.
3. The handler queues a `BitlyQueueable` Apex class that:

   * Sends the long URL to Bitly via a POST request.
   * Parses the Bitly JSON response.
   * Updates the Contact record with the shortened URL.
4. Errors from the API are logged in dedicated fields for troubleshooting.
5. The short URL is now available for users and public Experience Cloud visitors.

---

## Key Features

* **Automatic URL Shortening**: Converts long survey URLs into clean, shareable links.
* **Queueable Apex Processing**: Bulk-safe API callouts.
* **Secure Token Management**: Uses Named Credentials; public users never see the token.
* **Experience Cloud Integration**: Public-facing site to test functionality without login.
* **Error Logging**: API errors captured for easy debugging.

---

## Technology Stack

* **Frontend:** Salesforce Experience Cloud Site
* **Backend:** Apex Triggers, Queueable Apex, Named Credentials
* **API Integration:** Bitly API v4
* **Data:** Salesforce Contact Object (custom Survey Link field)

---
• User creates a contact and enters a long URL into the “Survey Link” field on the Contact record.

<img width="1081" height="538" alt="image" src="https://github.com/user-attachments/assets/2c568800-7d4a-4650-ab86-065ee26a9095" />

• A before-insert/update Apex Trigger invokes the ContactSurveyLinkHandler class.

<img width="890" height="284" alt="image" src="https://github.com/user-attachments/assets/4e210af3-94e1-4ff4-8072-b3d2b22cc1ed" />

• This handler: Calls the Bitly API v4 via a Queueable Apex class using a Named Credential.

<img width="895" height="218" alt="image" src="https://github.com/user-attachments/assets/b10a86ad-9d78-4ced-a238-64124eec2120" />

• Passes the long URL in a POST request.

<img width="896" height="305" alt="image" src="https://github.com/user-attachments/assets/28c5ee5b-c0f6-47f5-ab31-3d9ca7c3522c" />

• Parses the shortened URL from Bitly’s JSON response.

 <img width="898" height="216" alt="image" src="https://github.com/user-attachments/assets/978a610a-8ebd-47f5-a7fd-db726a04bca5" />

• The shortened URL is then automatically saved into the custom field "Survey Link" on the Contact.

 <img width="415" height="321" alt="image" src="https://github.com/user-attachments/assets/2ee79c16-b4a9-4f05-bf87-0ce83afc7d42" />

• Errors returned by the Bitly API are recorded in the designated Bitly error logging fields.

  <img width="418" height="348" alt="image" src="https://github.com/user-attachments/assets/ec286792-14b9-449a-a679-d3e8f7086a96" />







## Components

| Component                | Type            | Description                                             |
| ------------------------ | --------------- | ------------------------------------------------------- |
| ContactTrigger           | Apex Trigger    | Invokes URL shortening on Contact insert/update         |
| ContactSurveyLinkHandler | Apex Class      | Detects long URLs and enqueues Bitly callouts           |
| BitlyQueueable           | Apex Queueable  | Performs API callouts, parses response, updates Contact |
| Experience Cloud Site    | Salesforce Site | Public testing environment                              |

---

## Sample Apex Snippet

```apex
HttpRequest req = new HttpRequest();
req.setEndpoint('callout:Bitly_API/shorten');
req.setMethod('POST');
req.setHeader('Content-Type', 'application/json');
req.setHeader('Authorization', 'Bearer ' + getToken());
req.setBody(JSON.serialize(new Map{ 'long_url' => longUrl }));

HttpResponse res = new Http().send(req);
if (res.getStatusCode() == 200 || res.getStatusCode() == 201) {
    Map result = (Map)JSON.deserializeUntyped(res.getBody());
    return (String)result.get('link');
}
```

---

## Use Cases

* Salesforce API integration demo for developers
* Portfolio project showcasing Apex + external API usage
* Utility to automatically shorten survey URLs for Contact records.


