
# SMS Engagement

## Register and Unregister
Users can initiate registration by texting a keyword, for example "ROCK", to the Twilio service number. The system will capture the user's phone number and store it in a database for user registrations. Additionally, users can opt-opt of receiving messages by sending "STOP" to the service number.

```mermaid
sequenceDiagram
    autonumber
    participant User Phone
    participant Twilio
    participant Azure Function
    participant Database
    participant Admin Phone

    User Phone->>Twilio: SMS Message
    Twilio->>Azure Function: HTTP Post Register
    Azure Function->>+Database: Number registered
    Azure Function->>Twilio: Send confirmation
    Twilio->>User Phone: SMS Message
    User Phone-->>Twilio: Opt Out
    Twilio-->>Azure Function: HTTP Post OptOut
    Azure Function-->>Database: Number disenrolled
    Azure Function-->>Twilio: Send Confirmation
    Twilio-->>User Phone: SMS Message
```

## Send Event Notification Message
Admins can trigger sending a message to registered users by texting "promote [body]" to the service's number (provided by Twilio). The service will ensure that the number was initiated by an approved admin number. For additional security measures, the system could send approval messages and positive response from one or more additional admins.

```mermaid
sequenceDiagram
    autonumber
    participant User Phone
    participant Twilio
    participant Azure Function
    participant Database
    participant Admin Phone

    Admin Phone->>Twilio: SMS Message
    Twilio->>Azure Function: HTTP Post - PromoteEvent
    Azure Function->>Twilio: Approval message
    Twilio->>Admin Phone: SMS Message
    Admin Phone->>Twilio: Approval response
    Twilio->>Azure Function: Send Event Notification
    Azure Function->>+Database: Fetch registered users
    Azure Function->>Twilio: Send promotion SMS
    Twilio->>User Phone: SMS Message
```
