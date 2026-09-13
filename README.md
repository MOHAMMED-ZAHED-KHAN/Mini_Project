# 🎙️ Voice-Based Email System

Built a **Voice-Controlled Email System** assistant using **Python** that allows users to send and read emails through
spoken commands instead of manual typing. The application captures user speech through the microphone, converts
it into text using **Google Speech Recognition**, and uses **text-to-speech** to guide the user through the email
workflow.

The system supports key email actions including **sending emails, reading recent inbox messages, and managing
attachments**. Users can interact with the assistant using simple voice commands such as **SEND, READ, and EXIT**. The
application connects to Gmail services using **SMTP, IMAP, and the Gmail API**, making it a practical hands-free email
automation tool.

---

## 📌 Project Overview

The **Voice-Based Email System** acts as a simple voice assistant for email communication.

Instead of manually typing an email or opening an email client, the user can interact with the system using spoken commands.

The application provides three primary operations:

- 🎤 **SEND** – Compose and send an email using voice
- 📖 **READ** – Retrieve recent emails and have a selected email read aloud
- ❌ **EXIT** – Exit the application

The system uses **Google Speech Recognition** to convert spoken input into text and **pyttsx3** to convert system responses and email content into speech.

---

## ✨ Features

### 🎤 1. Voice Command Control

The application provides a voice-controlled menu.

The user can say:

```text
SEND
READ
EXIT
```

The system recognizes the command and performs the corresponding operation.

---

### 📧 2. Voice-Based Email Sending

The user can compose an email without manually typing the subject or message.

The application:

1. Asks the user to speak the subject.
2. Captures the user's voice through the microphone.
3. Converts speech into text.
4. Asks the user to speak the email body.
5. Converts the spoken message into text.
6. Connects to Gmail using SMTP.
7. Sends the email to the configured recipient.
8. Provides voice confirmation after successful transmission.

### Email Sending Workflow

```text
🎤 User speaks
       ↓
Speech Recognition
       ↓
Speech converted to Text
       ↓
Subject + Email Body
       ↓
Gmail SMTP
       ↓
Email Sent
       ↓
🔊 Voice Confirmation
```

---

### 📖 3. Voice-Based Email Reading

The application can retrieve recent emails from a Gmail inbox.

The system:

1. Connects to Gmail using IMAP.
2. Retrieves the latest 10 emails.
3. Announces the number of available emails.
4. Asks the user which email they want to read.
5. Accepts the email number through voice.
6. Identifies the requested email.
7. Retrieves the sender, subject, and body.
8. Reads the email content aloud using text-to-speech.

### Email Reading Workflow

```text
Gmail Inbox
     ↓
IMAP Connection
     ↓
Latest 10 Emails
     ↓
User selects email using voice
     ↓
Selected Email
     ↓
Sender + Subject + Body
     ↓
Text-to-Speech
     ↓
🔊 Email Read Aloud
```

---

## 🧠 Speech Recognition

The project uses the **SpeechRecognition** Python library and Google's speech recognition service.

The application captures audio from the system microphone and converts the speech into text.

### Speech Recognition Pipeline

```text
🎤 Microphone
      ↓
SpeechRecognition
      ↓
Google Speech Recognition
      ↓
Text
      ↓
Command / Email Content
```

The recognized text is then used for either command processing or email composition.

---

## 🔊 Text-to-Speech

The project uses **pyttsx3** to provide spoken feedback to the user.

### Text-to-Speech Pipeline

```text
Text
  ↓
pyttsx3
  ↓
🔊 Computer Voice
```

The application can speak messages such as:

```text
"Speak Now"

"You have chosen to send an email"

"The mail has been sent successfully"

"Your inbox is empty"

"The subject is..."

"The body is..."
```

The speech engine is initialized and configured with a selected voice and speech rate.

---

# 📡 Email Communication

The project uses two major email communication mechanisms:

## SMTP – Sending Emails

**SMTP (Simple Mail Transfer Protocol)** is used to send emails.

The application connects to Gmail using:

```text
SMTP Server: smtp.gmail.com
Port: 465
Security: SSL
```

Python's `smtplib` is used to establish the connection and send the email.

### SMTP Workflow

```text
Python Application
       ↓
SMTP SSL Connection
       ↓
smtp.gmail.com
       ↓
Gmail Server
       ↓
Recipient
```

---

## IMAP – Reading Emails

**IMAP (Internet Message Access Protocol)** is used to retrieve emails from Gmail.

The application connects to:

```text
IMAP Server: imap.gmail.com
```

and retrieves the latest 10 email messages.

### IMAP Workflow

```text
Python Application
       ↓
IMAP Connection
       ↓
imap.gmail.com
       ↓
Gmail Inbox
       ↓
Recent Emails
```

---

## SMTP vs IMAP

| Protocol | Purpose |
|---|---|
| **SMTP** | Sending emails |
| **IMAP** | Retrieving and reading emails |

---
## 🛠️ Technologies Used

### 🔹 Core Technologies

| Technology | Purpose |
|---|---|
| **Python** | Main programming language used to develop the application and integrate speech, email, and API functionality. |
| **Speech Recognition** | Captures the user's voice through the microphone and converts spoken commands and email content into text. |
| **Google Speech Recognition API** | Processes recorded audio and converts speech into text using `recognize_google()`. |
| **Text-to-Speech using pyttsx3** | Converts system responses and email content into speech for hands-free interaction. |
| **Gmail SMTP** | Used to send emails from the application to the recipient. |
| **Gmail IMAP** | Used to retrieve recent emails from the Gmail inbox for voice-based reading. |
| **Gmail API** | Provides programmatic access to Gmail functionality for creating and sending email messages. |
| **Google OAuth 2.0** | Provides authentication and authorization for accessing Google APIs securely. |

---

### 🔹 Python Libraries & Modules

| Library / Module | Purpose |
|---|---|
| **`speech_recognition`** | Captures microphone input and provides speech-to-text functionality. |
| **`pyttsx3`** | Converts text into speech and provides voice feedback to the user. |
| **`smtplib`** | Python SMTP client used to connect to Gmail and send emails. |
| **`easyimap`** | Used to connect to Gmail through IMAP and retrieve email messages. |
| **`email.message`** | Provides `EmailMessage` for creating structured email messages with sender, recipient, subject, and body. |
| **`email.mime`** | Provides MIME classes for creating multipart emails and handling attachments. |
| **`mimetypes`** | Determines the MIME/content type of files before attaching them to emails. |
| **`base64`** | Encodes email messages into Base64 format for Gmail API transmission. |
| **`pickle`** | Stores and retrieves authentication credentials/tokens for reuse. |
| **`re`** | Uses regular expressions to extract email numbers from voice commands such as `"email number 2"`. |
| **`os`** | Used for file and path operations and checking whether authentication files exist. |
| **`googleapiclient`** | Provides the Google API client used to interact with Gmail services. |
| **`google-auth-oauthlib`** | Provides Google's OAuth authentication flow for obtaining API authorization. |
| **`google-auth`** | Handles Google authentication credentials and token management. |

---

### 🔹 Email & API Technologies

| Technology | Purpose |
|---|---|
| **`SMTP_SSL`** | Establishes a secure SSL connection with Gmail's SMTP server for sending emails. |
| **STARTTLS** | Upgrades an SMTP connection to a secure TLS connection for encrypted email communication. |
| **IMAP Inbox Retrieval** | Retrieves recent email messages from the user's Gmail inbox. |
| **Gmail API Message Sending** | Enables email messages to be constructed, encoded, and sent programmatically through the Gmail API. |
| **OAuth2 Token-Based Authentication** | Uses access and refresh tokens to authenticate with Google APIs. |
| **MIME-Based Attachment Handling** | Creates multipart email messages and packages files such as text, images, and audio as attachments. |
| **Gmail App Password Authentication** | Provides app-specific authentication for Gmail SMTP/IMAP communication without using the main account password. |

---

### 🔹 Technology Workflow

```text
                         👤 USER
                           │
                           ▼
                    🎤 Microphone
                           │
                           ▼
                  Speech Recognition
                           │
                           ▼
              Google Speech Recognition
                           │
                           ▼
                    Speech → Text
                           │
                           ▼
                 Command Processing
                           │
                ┌──────────┼──────────┐
                │          │          │
                ▼          ▼          ▼
              SEND        READ       EXIT
                │          │
                ▼          ▼
          Gmail SMTP   Gmail IMAP
                │          │
                ▼          ▼
          Email Sent   Fetch Emails
                           │
                           ▼
                    Select Email
                    Using Voice
                           │
                           ▼
                  Email Information
                           │
                           ▼
                       pyttsx3
                           │
                           ▼
                    🔊 Text → Speech
                           │
                           ▼
                    Email Read Aloud

```

---

# 🧩 Main Components

The project consists of several major components.

### 1. Voice Input

Captures audio through the computer microphone.

```text
Microphone → Speech Recognition → Text
```

### 2. Command Processing

Processes commands such as:

```text
SEND
READ
EXIT
```

### 3. Email Sending

Uses Gmail SMTP to send the generated email.

### 4. Email Retrieval

Uses IMAP to retrieve recent emails.

### 5. Voice Email Selection

Allows the user to select an email by speaking its number.

For example:

```text
"Email number two"
```

The system extracts the number from the recognized speech.

### 6. Voice Output

Uses pyttsx3 to read responses and email content aloud.

---

# 🔢 Voice-Based Email Selection

The application supports selecting an email using spoken numbers.

For example:

```text
"Email number two"
```

The program extracts the numeric value using regular expressions.

It also supports common spoken-number variations such as:

```text
one
two
three
four
five
six
seven
eight
nine
ten
```

It additionally handles some speech-recognition variations such as:

```text
to  → 2
too → 2
for → 4
ate → 8
```

This makes voice-based email selection more flexible.

---

# 📎 Attachment Handling

The project also contains a Gmail API-based implementation for creating emails with attachments.

The MIME implementation supports different content types including:

- 📄 Text
- 🖼️ Images
- 🎵 Audio
- 📦 Other binary files

The general attachment workflow is:

```text
File
 ↓
Determine MIME Type
 ↓
Create MIME Object
 ↓
Attach File
 ↓
Encode Email
 ↓
Gmail API
```

> **Note:** Attachment handling exists in the project codebase, but the primary voice workflow does not currently demonstrate voice-based attachment selection.

---

# 🔐 Authentication

The project contains authentication mechanisms for Gmail communication and Google APIs.

## Gmail Authentication

SMTP and IMAP communication requires authentication with the Gmail account.

The project uses Gmail account credentials/app passwords for these operations.

## Google API Authentication

The Gmail API implementation uses Google's OAuth authentication flow.

```text
credentials.json
       ↓
Google OAuth
       ↓
User Authentication
       ↓
Access / Refresh Token
       ↓
Google API
```

Authentication tokens can then be reused for subsequent API operations.

---

# ⚙️ System Architecture

```text
                       ┌─────────────────────┐
                       │        USER         │
                       │   Voice Commands    │
                       └──────────┬──────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │ Speech Recognition  │
                       │    Speech → Text    │
                       └──────────┬──────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │  Command Processing │
                       └───────┬───┬───┬─────┘
                               │   │   │
                         SEND  │   │   │  EXIT
                               │   │   │
                               │   │   └──────────────► Exit
                               │   │
                               │   └──────────────────► READ
                               │                          │
                               ▼                          ▼
                    ┌───────────────────┐      ┌───────────────────┐
                    │   Speak Subject   │      │     Gmail IMAP    │
                    │     + Body        │      │ Retrieve Emails   │
                    └─────────┬─────────┘      └─────────┬─────────┘
                              │                          │
                              ▼                          ▼
                    ┌───────────────────┐      ┌───────────────────┐
                    │    Gmail SMTP     │      │   Select Email    │
                    │    Send Email     │      │    Using Voice    │
                    └─────────┬─────────┘      └─────────┬─────────┘
                              │                          │
                              ▼                          ▼
                    ┌───────────────────┐      ┌───────────────────┐
                    │    Email Sent     │      │   Text-to-Speech  │
                    └───────────────────┘      └─────────┬─────────┘
                                                         │
                                                         ▼
                                                  🔊 Email Read
```

---

# 🔄 Complete Application Flow

```text
                     START
                       │
                       ▼
             Voice Assistant Starts
                       │
                       ▼
               Welcome Message
                       │
                       ▼
             Ask User for Command
                       │
             ┌─────────┼─────────┐
             │         │         │
             ▼         ▼         ▼
           SEND      READ      EXIT
             │         │         │
             │         │         └──────► END
             │         │
             │         ▼
             │    Connect to IMAP
             │         │
             │         ▼
             │   Retrieve 10 Emails
             │         │
             │         ▼
             │   Ask Email Number
             │         │
             │         ▼
             │   Retrieve Selected
             │         │
             │         ▼
             │  Read Email Aloud
             │
             ▼
       Ask for Subject
             │
             ▼
       Speech → Text
             │
             ▼
        Ask for Body
             │
             ▼
       Speech → Text
             │
             ▼
       Connect to SMTP
             │
             ▼
        Send Email
             │
             ▼
      Voice Confirmation
             │
             ▼
       Return to Menu
```

---

# 📂 Project Structure

A simplified representation of the project is:

```text
Voice-Based-Email/
│
├── final.py
├── attach.py
├── quickstart.py
├── tempCodeRunnerFile.py
├── Source_code(Voice Based Email).txt
└── README.md
```

---

# ▶️ How to Run

## 1. Clone the Repository

```bash
git clone https://github.com/MOHAMMED-ZAHED-KHAN/Mini_Project.git
```

Navigate to the project directory:

```bash
cd Mini_Project/ZAHED_INDEPENDENT_PROJECT_Voice-Based-Email-main
```

---

## 2. Install Required Libraries

Install the required Python packages:

```bash
pip install SpeechRecognition
pip install pyttsx3
pip install easyimap
pip install google-api-python-client
pip install google-auth-httplib2
pip install google-auth-oauthlib
```

If microphone support is required, install PyAudio according to your operating system.

---

## 3. Configure Gmail Authentication

The application requires Gmail authentication for sending and reading emails.

For security, credentials should be stored using environment variables or another secure secrets mechanism instead of hard-coding them inside Python files.

Example:

```python
import os

EMAIL = os.getenv("EMAIL")
EMAIL_PASSWORD = os.getenv("EMAIL_PASSWORD")
```

---

## 4. Run the Application

Run the main Python program:

```bash
python final.py
```

The application will start the voice-controlled email assistant.

---

# 🖥️ Example Interaction

### Starting the application

```text
Welcome to voice controlled email services

What do you want to do?
Speak SEND to send email, READ to read email, or EXIT to exit
```

### Sending an email

```text
User: SEND

System: Please speak the subject of your email

User: Meeting tomorrow

System: Please speak the body of your email

User: The meeting will start at 10 AM

System: The mail has been sent successfully
```

### Reading an email

```text
User: READ

System: You have 10 recent emails.

System: Please say the serial number of the email you want to read.

User: Email number two

System: The mail is from example@gmail.com

System: The subject is Project Meeting

System: The body is ...
```

---

# 🛡️ Error Handling

The application includes basic error handling for different situations.

### Speech Recognition Error

If speech cannot be recognized:

```text
Sorry, could not recognize what you said
```

### Empty Inbox

If no emails are available:

```text
Your inbox is empty.
```

### Invalid Email Number

If the selected email number is outside the available range:

```text
Invalid email number.
```

### Email Sending Failure

If the email cannot be sent:

```text
Failed to send the email.
```

### Email Reading Failure

If an error occurs while retrieving an email:

```text
An error occurred while reading the email.
```

---

# 📊 Results

The project successfully demonstrates a **working voice-controlled email communication workflow**.

### Implemented Functionality

- ✅ Voice command recognition
- ✅ Voice-controlled menu
- ✅ Voice-based email subject input
- ✅ Voice-based email body input
- ✅ Gmail SMTP integration
- ✅ Gmail IMAP integration
- ✅ Retrieval of recent emails
- ✅ Voice-based email selection
- ✅ Reading sender information aloud
- ✅ Reading email subject aloud
- ✅ Reading email body aloud
- ✅ Text-to-speech feedback
- ✅ Basic speech-recognition error handling
- ✅ Invalid email-number handling
- ✅ Email sending error handling
- ✅ Email reading error handling
- ✅ MIME-based attachment handling
- ✅ Gmail API integration

The project demonstrates how a voice interface can be integrated with real-world email services to create a **hands-free email communication system**.

---

# 🎯 Applications

The Voice-Based Email System can be useful in situations where users want to interact with email without relying heavily on a keyboard or graphical interface.

Potential applications include:

- 🎙️ Hands-free email communication
- ♿ Accessibility-oriented interfaces
- 🖥️ Voice-controlled desktop applications
- 🤖 Personal voice assistants
- 📧 Automated email communication
- 🎤 Voice-based human-computer interaction

---

# 🔮 Future Enhancements

The project can be further improved with:

- [ ] Dynamic recipient selection through voice
- [ ] Voice-based email replies
- [ ] Voice-based email forwarding
- [ ] Voice-based attachment selection
- [ ] Better natural-language command processing
- [ ] Support for multiple email accounts
- [ ] Improved speech-recognition error recovery
- [ ] Graphical user interface
- [ ] Web-based interface
- [ ] Mobile application
- [ ] Support for additional email providers
- [ ] Secure environment-variable based authentication
- [ ] Voice-based contact management
- [ ] Email search using natural-language voice commands

---

# 📚 Key Concepts Demonstrated

This project demonstrates practical implementation of:

```text
Python
 │
 ├── Speech Recognition
 │
 ├── Text-to-Speech
 │
 ├── Microphone Input
 │
 ├── Regular Expressions
 │
 ├── Exception Handling
 │
 ├── SMTP
 │
 ├── IMAP
 │
 ├── Gmail API
 │
 ├── OAuth Authentication
 │
 ├── MIME / Email Handling
 │
 └── API Integration
```

---

# 💡 Learning Outcomes

Through this project, the following concepts were practically implemented:

- Working with Python libraries and external APIs
- Capturing and processing microphone input
- Converting speech into text
- Converting text into speech
- Implementing voice-based command processing
- Sending emails using SMTP
- Retrieving emails using IMAP
- Handling email content programmatically
- Working with MIME email structures
- Implementing Google API authentication
- Handling exceptions and invalid user input
- Building a practical automation application

---

# 🚀 Project Highlights

### What I Built

> A voice-controlled email assistant that allows users to send and read Gmail messages through spoken commands.

### Core Technologies

```text
Python
Speech Recognition
Google Speech Recognition
pyttsx3
SMTP
IMAP
Gmail API
OAuth
MIME
Regular Expressions
```

### Core Achievement

> Integrated voice input, voice output, and real-world Gmail communication into a single Python application to provide a hands-free email experience.

---

# 👨‍💻 Author

## Mohammed Zahed Khan

**B.Tech – Computer Science & Engineering (AI & ML)**

---

# ⭐ Repository

If you found this project useful or interesting, consider giving the repository a ⭐.

**GitHub Repository:**

https://github.com/MOHAMMED-ZAHED-KHAN/Mini_Project/tree/main/ZAHED_INDEPENDENT_PROJECT_Voice-Based-Email-main
