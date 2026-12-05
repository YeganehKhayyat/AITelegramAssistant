# AI Telegram Assistant
## Phase 0: System Analysis and Design

**Document:** Software Requirements Specification (SRS)  
**Project:** AI-Powered Telegram Personal Assistant  
**Phase:** 0 — Requirements Analysis and System Design  
**Version:** 1.0

---

# 1. User Categories and Expected Behavior

Before designing the system, we need to identify the types of users it will interact with.

Our Userbot will encounter several categories of users:

| User Category | Expected Behavior |
|---|---|
| Unknown Users | AI-powered responses |
| Saved Contacts | AI-powered responses |
| Close Friends | Different responses or no response |
| Blocked Users | No response |
| Account Owner | No response |
| Telegram Bots | No response |

---

# 2. Edge Case Identification

An **Edge Case** is an unusual or exceptional situation that may not occur during normal operation but could cause problems if the system is not designed to handle it.

The following scenarios should be considered:

### 2.1. Multiple Consecutive Messages
A user sends three messages in a row before receiving an AI response.

### 2.2. Duplicate Messages
Telegram delivers the same event to the application more than once.

### 2.3. Delayed AI Responses
The connection to OpenAI is slow, or an API request times out.

### 2.4. Extremely Long Messages
The input exceeds the model's token limit.

### 2.5. Non-Text Messages
A user sends an image, voice message, sticker, or file.

### 2.6. Concurrent Conversations
Multiple users send messages to the account at the same time.

### 2.7. API Errors
The API encounters issues related to billing, permissions, or connectivity.

### 2.8. Reply Loops
The bot accidentally responds to its own outgoing messages.

### 2.9. Failed Message Delivery
The AI successfully generates a response, but Telegram fails to deliver it.

### 2.10. Application Restart
The application restarts and must not send duplicate responses to previously processed messages.

---

# 3. Proposed System Architecture

The system will follow a modular architecture in which each component has an independent responsibility.

This separation allows individual components to be modified or replaced without requiring changes to the entire application.

For example, if we decide to replace the AI provider in the future, the Telegram message-handling logic should not need to be rewritten.

### 3.1. Message Processing Workflow

```mermaid
flowchart TD
    A["Telegram Incoming Message"] --> B["Message Handler"]
    B --> C{"Private Message?"}
    C -->|No| X["Ignore"]
    C -->|Yes| D["User Filter"]
    D --> E{"Allowed to Reply?"}
    E -->|No| X
    E -->|Yes| F["Duplicate Checker"]
    F --> G["Message Queue"]
    G --> H["Context Manager"]
    H --> I["OpenAI Service"]
    I --> J["Response Validator"]
    J --> K["Telegram Sender"]
    K --> L["Log and Save State"]
```

### 3.2. Important Architectural Considerations

The following concepts will be incorporated into the system from the beginning:

- **Rate Limiting:** Preventing excessive API requests.
- **Retry Policy:** Implementing controlled retries when temporary errors occur.
- **Timeout:** Preventing the application from waiting indefinitely.
- **Logging:** Recording errors and important system events.
- **Context Isolation:** Keeping each user's conversation history completely separate.
- **Idempotency:** Ensuring that an incoming message is not processed more than once.
- **Privacy:** Storing conversation data only when necessary.

---

# 4. Functional Requirements

Functional requirements define exactly what the system is expected to do.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Receive private messages. | Essential |
| FR-02 | Identify saved contacts and unknown users. | Essential |
| FR-03 | Ignore close friends. | Essential |
| FR-04 | Combine consecutive messages. | Essential |
| FR-05 | Maintain independent conversation contexts. | Essential |
| FR-06 | Integrate with OpenAI. | Essential |
| FR-07 | Analyze images and audio. | Future Enhancement |
| FR-08 | Generate formal responses. | Essential |
| FR-09 | Require human approval for selected users. | Essential |
| FR-10 | Automatically send responses to authorized users. | Essential |
| FR-11 | Record errors and system events. | Essential |
| FR-12 | Provide the ability to stop automatic responses. | Essential |

---

# 5. Conversation and Context Management

Each user must have an independent conversation context.

This ensures that information from one conversation never interferes with another.

### Example

**User A**

- Status: Active
- Conversation topic: Project collaboration
- Previous messages: Stored independently
- Conversation summary: Maintained separately

**User B**

- Status: Active
- Conversation topic: University-related questions
- Previous messages: Stored independently
- Conversation summary: Maintained separately

> Information belonging to one user must never be included in another user's conversation context.

### 5.1. Message Aggregation Workflow

Instead of sending every incoming message to OpenAI separately, consecutive messages should be collected and processed together.

For example, a user sends:

1. Hello.
2. Good afternoon.
3. I wanted to ask you something about the project.

Rather than generating three separate AI requests, the system combines these messages into a single conversation input.

```mermaid
sequenceDiagram
    participant U as User
    participant T as Telegram
    participant Q as Message Queue
    participant AI as OpenAI

    U->>T: Hello
    T->>Q: Add message
    U->>T: Good afternoon
    T->>Q: Add message
    U->>T: Question about the project
    T->>Q: Add message

    Note over Q: Wait for a quiet period

    Q->>AI: Combined conversation
    AI-->>Q: One response
    Q-->>T: Send response
    T-->>U: Reply
```

The initial design will use a configurable quiet period, for example, five seconds.

If another message arrives during this period, the waiting time will be reset.

---

# 6. Hybrid Human Approval System

Human approval is one of the most important components of the project.

The system will support three response modes:

| Mode | Behavior |
|---|---|
| `AUTO` | The response is sent automatically. |
| `APPROVAL` | The response is generated and waits for human approval. |
| `IGNORE` | No response is sent. |

### 6.1. Proposed Initial Rules

- Ordinary messages from unknown users: Automatically send a response.
- Selected users in the approval list: Send only after human approval.
- Sensitive messages or requests involving commitments on behalf of the account owner: Require human approval.
- Friends and saved contacts: Ignore.

### 6.2. Examples

An ordinary message:

> "Hello, would you have time to discuss a project?"

An automatic response may be appropriate.

However, consider the following message:

> "Can I officially confirm the collaboration agreement on your behalf?"

The system must not make this decision independently.

Important decisions or commitments on behalf of the account owner must always require explicit approval.

---

# 7. Non-Functional Requirements

Non-functional requirements define the quality attributes of the system, including its reliability, security, performance, and maintainability.

| ID | Attribute | Design Criteria |
|---|---|---|
| NFR-01 | Security | Secure storage of API keys and session credentials. |
| NFR-02 | Reliability | Proper error handling to prevent the entire application from crashing. |
| NFR-03 | Performance | Asynchronous message processing. |
| NFR-04 | Scalability | Ability to support an increasing number of conversations. |
| NFR-05 | Maintainability | Modular application architecture. |
| NFR-06 | Privacy | Data isolation and minimal data retention. |
| NFR-07 | Availability | Ability to run continuously on a VPS. |
| NFR-08 | Observability | Logging and processing status tracking. |

---

# 8. Edge Case Handling

The following table identifies exceptional situations that could cause incorrect responses, processing failures, or unintended behavior.

| Category | Edge Case | Expected Behavior |
|---|---|---|
| Telegram | Message received from a group | Ignore |
| Telegram | Message received from a channel | Ignore |
| Telegram | Message received from a bot | Ignore |
| Telegram | Message sent by the account owner | Ignore |
| User | A user is added to contacts while the application is running | Re-check user status |
| User | A user becomes blocked | Stop processing |
| Message | Duplicate message | Process only once |
| Message | Multiple consecutive messages | Aggregate messages |
| Message | Empty message | Ignore |
| Message | Extremely long message | Apply limits and process safely |
| Message | Corrupted or undownloadable image | Refer for manual review |
| Message | Invalid audio file | Refer for manual review |
| AI | Request timeout | Limited retries |
| AI | Rate limit error | Apply backoff strategy |
| AI | Empty AI response | Do not send |
| AI | Inappropriate AI output | Do not send; require review |
| AI | AI misunderstands the conversation context | Do not send high-risk responses |
| Storage | SQLite error | Stop processing safely |
| Network | Internet connection failure | Queue messages and recover |
| Telegram | Message-sending restriction | Stop repeated attempts |
| Approval | Delayed approval | Validate response before sending |
| Approval | Response rejected | Do not send |
| Approval | An outdated response is approved | Prevent sending outdated responses |
| Concurrency | Multiple simultaneous messages | Maintain separate queues per user |
| Restart | Application restarts | Recover state without duplicate responses |

---

# 9. Critical System Invariants

The following rules must always hold true throughout the application's execution.

These invariants are essential for preventing unexpected behavior and maintaining system integrity.

1. Every incoming message must be processed only once.
2. Each user must have access only to their own conversation context.
3. Outgoing messages from the account must never re-enter the incoming message processing pipeline.
4. Automatic responses must not be sent when the sender's identity is uncertain.
5. Responses requiring approval must never be sent without explicit approval.
6. Outdated responses must not be sent after newer messages have arrived.
7. The application must never generate fabricated responses when the AI service fails.
8. No important request or commitment must be made on behalf of the account owner without explicit approval.

---

# 10. Project Design Summary

The AI Telegram Assistant is designed as a modular, AI-powered personal messaging assistant.

Its core responsibilities include:

- Receiving and filtering private Telegram messages.
- Identifying different user categories.
- Aggregating consecutive messages.
- Maintaining isolated conversation contexts.
- Integrating with OpenAI for intelligent response generation.
- Supporting text, image, and audio processing.
- Managing automatic and human-approved responses.
- Handling exceptional situations and application failures.
- Maintaining security, privacy, and system reliability.

The architecture is designed to support future improvements without requiring a complete redesign of the application.

**End of Phase 0 — Requirements Analysis and System Design.**