# 2a_Stop_and_Wait_Protocol
## Name : Ritesh DP
## Reg. No. : 212225040339
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM

### Client
```python
import socket 
s=socket.socket() 
s.connect(('localhost',9000)) 
while True: 
    print(s.recv(1024).decode()) 
    s.send("Acknowledgement Recived".encode())
```
### Server

```python
import socket 
s=socket.socket() 
s.bind(('localhost',9000)) 
s.listen(5) 
c,addr=s.accept() 
while True: 
    i=input("Enter a data: ") 
    c.send(i.encode()) 
    ack=c.recv(1024).decode() 
    if ack: 
        print(ack) 
        continue 
    else: 
        c.close() 
        break
```
## OUTPUT

<img width="1917" height="1022" alt="2 a" src="https://github.com/user-attachments/assets/1ef01493-ef55-40ab-8989-41d6460120ee" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
