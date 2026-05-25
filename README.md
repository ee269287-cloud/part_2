QuickChatApp

QuickChatApp is a Java-based messaging application developed for a programming assignment.  
The application allows users to send messages, validate recipient numbers, generate message IDs and hashes, and perform message-related unit tests using JUnit.


Features

- User-friendly menu system
- Send messages
- Generate unique 10-digit Message IDs
- Validate recipient cell phone numbers
- Check message length (maximum 250 characters)
- Generate automatic message hashes
- Display total messages sent
- JUnit testing support
- "Coming Soon" placeholder for recently sent messages


Technologies Used

- Java
- NetBeans IDE
- JUnit 5


Project Structure

QuickChatApp
│
├── src
│ └── quickchatapp
│ ├── Main.java
│ └── Message.java
│
└── test
└── quickchatapp
└── MessageTest.java



How the Application Works

When the application starts, the user is presented with the following menu:

1. Send Messages
2. Show recently sent messages
3. Quit

Send Messages
The user can:
- Enter a recipient cell phone number
- Enter a message
- Validate the message
- Generate a message ID
- Generate a message hash

Message Rules
- Message IDs must be 10 digits
- Messages cannot exceed 250 characters
- Recipient numbers must include an international code (e.g. +27)


Example Output

Welcome to QuickChat

1. Send Messages
2. Show recently sent messages
3. Quit

Choose option: 1

Enter recipient number: +27718693002
Enter message: Hi Mike

Generated ID: 4829103847
Cell phone number successfully captured.
Message ready to send.

Unit Tests Included

The project includes JUnit tests for:

- Message length validation
- Recipient number validation
- Message ID validation
- Message hash creation
