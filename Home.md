The solution provides a sample configuration for registering records as recipients as well as sending of notifications to the recipients. In this sample we are using the contact and system user entities as recipients to target a theoretical customer or internal user/employee. 

Notiivy uses a field to classify recipients known as _Recipient Category_. By setting the category on the recipient record, you are able to target different audiences when using the '_Send a notification to many recipients_' action based on their purpose in Dynamics 365 i.e. Customer, User, Team A, Team B, Victoria Team, WA Team, Sales Team etc.

The Dynamics 365 solution consists of the following components:

* Entities
* * Contact
* * User
* * Notification
* * Notification Template

* Flows
* * Send notification to recipient
* * Add user as Notiivy recipient
* * Add contact as Notiivy recipient
