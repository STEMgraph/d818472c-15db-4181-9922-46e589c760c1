<!---
{
  "id": "d818472c-15db-4181-9922-46e589c760c1",
  "teaches": "Cpp: A TCP Echo Server and Client with POSIX Sockets",
  "depends_on": [
    "5adc24d3-4054-453e-80dd-30a820be8ed3",
    "c32afdd3-48c3-4ff2-b5f7-a2179a2f8093"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-12-17",
  "keywords": [
    "C++",
    "sockets",
    "TCP",
    "POSIX",
    "socket",
    "bind",
    "listen",
    "accept",
    "connect",
    "send",
    "recv",
    "echo server",
    "netcat",
    "g++"
  ]
}
--->

# Cpp: A TCP Echo Server and Client with POSIX Sockets

> In this exercise you write a TCP echo server and a matching client in C++ with the POSIX socket API (`socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `close`), test the server with `nc` first and with your own client afterwards, and watch what happens when the client disappears. No `sudo` is required.

## Introduction

A **socket** is the endpoint of a communication between two programs. In C and C++ on Linux it is a file descriptor, an `int`, just like the one `open` returns. The API is the same on every POSIX system and is the foundation below almost every network library.

A **TCP** connection is established between a *server*, which waits, and a *client*, which starts the conversation. Each side makes a fixed sequence of calls:

| Server | Client | Meaning |
|---|---|---|
| `socket()` | `socket()` | create an endpoint (`AF_INET`: IPv4, `SOCK_STREAM`: TCP) |
| `bind()` | | attach the endpoint to a local IP address and port |
| `listen()` | | mark it as passive: incoming connections may queue up |
| `accept()` | `connect()` | server blocks until a client arrives; `accept` returns a *new* socket for this one connection |
| `recv()` / `send()` | `send()` / `recv()` | exchange bytes |
| `close()` | `close()` | end the connection |

Three details are the usual stumbling blocks. First, addresses and ports travel in **network byte order** (big endian): `htons` and `htonl` convert from the host's order, `ntohs` back. Second, TCP is a **stream** of bytes without message boundaries: `recv` returns *some* bytes, and `send` may write less than you asked for (you will deal with this properly in the next exercise). Third, every call can fail, and the reason is in `errno`; `perror` prints it.

`nc` (netcat) is a small tool that is both a simple client and a simple server. It lets you test one side without having written the other.

You need `g++` and `nc`. Everything runs on the loopback address `127.0.0.1`, so no other machine is involved.

### 1.1) Further Readings and Other Sources

* [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
* `man 2 socket`, `man 2 bind`, `man 2 listen`, `man 2 accept`, `man 2 connect`, `man 2 recv`, `man 2 send`, `man 7 tcp`
* [GNU C Library: Sockets](https://www.gnu.org/software/libc/manual/html_node/Sockets.html)
* [STEMgraph: C Compiler: Passing arguments to main with argc/argv](https://github.com/STEMgraph/5adc24d3-4054-453e-80dd-30a820be8ed3)

## Tasks

### Task 1: The server

```bash
mkdir -p ~/echo && cd ~/echo
```

Create `server.cpp`. Read it line by line before you compile it: the numbered comments follow the table above.

```cpp
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>

#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <iostream>
#include <string>

[[noreturn]] static void die(const std::string& what) {
    std::perror(what.c_str());   // prints "what: strerror(errno)"
    std::exit(1);
}

int main(int argc, char** argv) {
    const std::uint16_t port = argc > 1 ? static_cast<std::uint16_t>(std::stoi(argv[1])) : 5000;

    int srv = socket(AF_INET, SOCK_STREAM, 0);              // 1. an endpoint for TCP over IPv4
    if (srv < 0) die("socket");

    int yes = 1;                                            // allow a quick restart after Ctrl-C
    setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);

    sockaddr_in addr{};                                     // 2. an address: IP and port
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);          // 127.0.0.1
    addr.sin_port = htons(port);                            // network byte order!
    if (bind(srv, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) die("bind");

    if (listen(srv, 5) < 0) die("listen");                  // 3. passive socket, queue of 5
    std::cout << "listening on 127.0.0.1:" << port << std::endl;

    while (true) {
        int conn = accept(srv, nullptr, nullptr);           // 4. blocks until a client connects
        if (conn < 0) die("accept");
        std::cout << "client connected" << std::endl;

        char buf[1024];
        ssize_t n;
        while ((n = recv(conn, buf, sizeof buf, 0)) > 0) {  // 5. n == 0: the client has closed
            ssize_t sent = 0;
            while (sent < n) {                              // send may write less than asked
                ssize_t m = send(conn, buf + sent, n - sent, 0);
                if (m < 0) die("send");
                sent += m;
            }
        }
        if (n < 0) std::perror("recv");
        close(conn);                                        // 6. one connection done
        std::cout << "client disconnected" << std::endl;
    }
}
```

```bash
g++ -std=c++17 -Wall -Wextra -o server server.cpp
./server 5000
```

The server prints `listening on 127.0.0.1:5000` and then waits in `accept`. Leave it running and open a second terminal.

### Task 2: Test the server with nc

In the second terminal:

```bash
nc 127.0.0.1 5000
```

Type a line and press Enter: the server sends it back. Press Ctrl-D (end of input) and watch the server terminal: it reports the disconnect and waits for the next client. Check the listening socket from the outside:

```bash
ss -tln | grep 5000
```

Start `nc` a second time while the first is still connected. The second `nc` connects (the kernel completes the handshake for queued connections) but gets no echo until the first one is gone. Why? Look at the structure of the loop in `main`.

Stop the server with Ctrl-C and start it again right away. It works because of `SO_REUSEADDR`. Remove the `setsockopt` line, rebuild, start the server, connect with `nc` and keep it open, then stop the server with Ctrl-C (so the server side closes first) and restart it right away. What error do you get and what does the kernel keep around (`ss -tan | grep 5000`, look for `TIME-WAIT`)? Put the line back afterwards.

### Task 3: The client

Create `client.cpp`. It reads lines from standard input, sends each one, and prints the echo.

```cpp
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>

#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <iostream>
#include <string>

[[noreturn]] static void die(const std::string& what) {
    std::perror(what.c_str());
    std::exit(1);
}

int main(int argc, char** argv) {
    const std::string host = argc > 1 ? argv[1] : "127.0.0.1";
    const std::uint16_t port = argc > 2 ? static_cast<std::uint16_t>(std::stoi(argv[2])) : 5000;

    int sock = socket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) die("socket");

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    if (inet_pton(AF_INET, host.c_str(), &addr.sin_addr) != 1) {   // text -> binary address
        std::cerr << "not an IPv4 address: " << host << "\n";
        return 1;
    }
    if (connect(sock, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) die("connect");

    std::string line;
    while (std::getline(std::cin, line)) {
        line += '\n';
        if (send(sock, line.data(), line.size(), 0) < 0) die("send");

        char buf[1024];
        ssize_t n = recv(sock, buf, sizeof buf, 0);       // the echo of this line
        if (n < 0) die("recv");
        if (n == 0) { std::cerr << "server closed the connection\n"; break; }
        std::cout << "echo: " << std::string(buf, static_cast<std::size_t>(n));
    }
    close(sock);
}
```

```bash
g++ -std=c++17 -Wall -Wextra -o client client.cpp
./server 5000 &
printf 'hello\nworld\n' | ./client 127.0.0.1 5000
```

Which server calls match the `connect` of the client, and which output of the server shows that the client really connected?

### Task 4: Provoke the errors

Try each of these and read the message that `perror` prints:

```bash
./client 127.0.0.1 5999 < /dev/null     # nobody listens on this port
./client localhost 5000 < /dev/null     # not an IPv4 address in dotted form
./server 5000                            # a second server on the same port
```

Then connect with `nc`, stop the *server* with Ctrl-C while the client is still connected, and type another line in `nc`. What does `nc` do?

### Task 5: Make it yours (optional)

Change the server so that it echoes the text in upper case (`std::toupper`), or so that it writes a line `received N bytes` to its own standard output for every `recv`. Then add a *second* client that connects to a server that you start on a different port, passed as `argv[1]`.

## Questions

- In which order do you call `socket`, `bind`, `listen` and `accept`, and what does each one add?
- Why does `accept` return a new file descriptor, and what do you do with the first one?
- What does `recv` return when the peer has closed the connection, and what when an error happened?
- Why is the `send` in the server wrapped in a loop?
- What does `htons(5000)` do on your machine, and why would the program break on a big-endian machine without it?
- Why can the server only serve one client at a time, and what would you need to change to serve several (name two approaches)?
- Why does the client in this exercise only work with the echo server's behaviour? (Hint: what if the server sent the echo in two pieces?)

## Advice

Check the return value of **every** socket call, at least while you learn. A missing check on `bind` or `connect` shows up later as a confusing error in an unrelated call. Treat `recv` as "give me up to N bytes" and never as "give me one message". Start the server on a port above 1024: ports below are reserved for privileged programs, and you do not need `sudo` for any of this. Use `ss -tlnp` and `nc` as your first debugging tools before you suspect your code.
