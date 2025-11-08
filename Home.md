Welcome to the SocketCalculator wiki!

# Java Socket Calculator

## ABSTRACT: By using a Java-based socket program, a calculator program is implemented through interaction between a server and a client. In addition, multiple clients can be processed in parallel using multithreads. Through this, it is possible to understand socket programming.

## SOURCE
-Client.java: Enter the operation options and two numbers and pass them to the server.
-Server.java: It manages multiple clients through multi-threads and performs the operations requested by the clients.
-config.java: Manage the server's IP and port by reading the server_info.dat file.

### EXAMPLE
☐ Server Console
Waiting to connect...
New client connection successful

☐ Client Console
1. Add
2. Subtract
3. Multiply
4. Divide
5. Modulus
6. Power
7. Finish
Choice: 3
Enter first number: 2
Enter second number: 5
Result is: 10.0

☐ Configuration File
localhost
3622