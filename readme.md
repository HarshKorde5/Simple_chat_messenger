# Java Chat Messenger

This is a simple **Client-Server Chat Messenger** built using **Java Sockets**.  
It allows basic text communication between a server and a single client over TCP.

---

## Features
- Server listens on **port 2100**.
- Client connects to the server using `localhost` and port `2100`.
- Supports **two-way communication** between server and client.
- Console-based input and output.
- Terminates when the client types `"end"`.

---

## Project Structure
```
Server.java   # Server-side code
Client.java   # Client-side code
```

---

## How It Works
1. Start the **Server**:
   ```bash
   javac Server.java
   java Server
   ```
   The server will start listening on port **2100**.

2. Start the **Client** (in a new terminal window):
   ```bash
   javac Client.java
   java Client
   ```
   The client will attempt to connect to the server at `localhost:2100`.

3. Start chatting:
   - Messages typed in the **client** are sent to the server.
   - Server can respond back via console input.
   - Type `end` on the **client side** to terminate the chat.

---

## Example
**Server Side:**
```
Server Application is running...
Server is running at port number : 2100
Server and client connection is successful
Client says : Hello
Enter message for client :
```

**Client Side:**
```
Client Application is running...
Client is waiting for connection
Enter message for server :
Hello
Server says : Hi, how are you?
```

---

## Requirements
- Java (JDK 8 or later)
- Terminal/Command Prompt

---

## Limitations
- Only supports **one client and one server**.
- Communication is **sequential and blocking** (client speaks first, then server responds).
- No support for multiple clients, file sharing, or encryption.

---

## Future Enhancements
- Multi-client support using threads.
- GUI-based chat (Swing/JavaFX).
- Persistent chat history.
- Encryption for secure communication.
- File sharing feature.

---


**Contributing**

Contributions to this project are welcome! If you encounter any issues or have suggestions for improvements, please feel free to submit a pull request.

---



**Contact**

📧 Email: harshkorde05@gmail.com 

🌐 LinkedIn: [linkedin.com/in/harshkorde](https://www.linkedin.com/in/harshkorde)

For any further questions or inquiries, feel free to reach out. We are happy to assist you with any queries.