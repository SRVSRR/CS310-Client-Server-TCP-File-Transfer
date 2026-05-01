# CS310 Assignment 1: File Transfer Application

## Contributing
Rohan Nand: S11234883
Zhixian Chen：S11230686

## Project Description
This project achieves a simple TCP file transfer application by implementing a server and client using TCP sockets in Python3

## Prerequisites
Ensure Python 3 is installed and added into system path on system
Ensure fileserver.py, client.py and the files to be transferred are under the same directory

## How to run
1. Run "Python3 fileserver.py" in a terminal at first, console will print a message showing the server is waiting for a connection from client
2. Run "Python3 client.py" in a separate terminal, it will connect to the server automatically and prompt users to enter the name of the file to be downloaded
3. Once file transferred, client process will be terminated. The connection between server and client closes

## Functionalities
1. This project achieves TCP 3-way handshakes by python built-in library and custom application-layer protocol.
2. The server validates file request from the client and prevents Path Traversal attacks
3. The file will be read in binary mode and transferred through multiple 4096-byte data chunks to achieve reliable communications
4. During file transmission, the download percentage be displayed and updated on time
5. Connection error and I/O error will be handled and displayed

