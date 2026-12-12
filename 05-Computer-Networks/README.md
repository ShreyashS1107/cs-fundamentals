# Computer Networks

Computer networks allow systems to exchange data using layered protocols and agreed message formats.

## Network layers and encapsulation

- **Definition:** A network model divides communication responsibilities into layers; encapsulation adds protocol-specific information as data moves through layers.
- **Simple explanation:** Each layer handles one part of delivery and relies on services from the layer below.
- **Real-world example:** An application message is carried by a transport protocol, then an Internet-layer packet, then a link-layer frame.
- **Important points:** OSI is a seven-layer reference model; the Internet protocol suite is commonly described with fewer layers. Layer mappings are useful models, not perfect one-to-one correspondences.
- **Common interview questions and answers:**
  - **Q: Why use layers?** A: They separate responsibilities and let protocols evolve behind defined interfaces.
  - **Q: What is encapsulation?** A: Wrapping data with the headers or other control information required by a lower protocol layer.

## TCP and UDP

- **Definition:** TCP is a connection-oriented transport protocol providing an ordered, reliable byte stream; UDP is a connectionless datagram transport with fewer built-in delivery guarantees.
- **Simple explanation:** TCP handles retransmission and ordering; UDP sends independent datagrams without guaranteeing delivery or order.
- **Real-world example:** A file transfer commonly uses a reliable stream; a real-time application may choose datagrams when timeliness matters and can handle loss itself.
- **Important points:** TCP does not preserve application message boundaries. UDP does not guarantee delivery, ordering, or duplicate protection. Protocol choice depends on application needs.
- **Common interview questions and answers:**
  - **Q: Does UDP guarantee delivery?** A: No. Applications that need reliability must provide it at another layer.
  - **Q: Does TCP send one application write as one network packet?** A: Not necessarily; TCP is a byte stream and does not preserve application write boundaries.

## HTTP and HTTPS

- **Definition:** HTTP is an application-layer protocol for request/response communication; HTTPS is HTTP protected by TLS.
- **Simple explanation:** HTTP describes web exchanges; HTTPS adds an encrypted and authenticated connection when configured and validated correctly.
- **Real-world example:** A browser sends an HTTPS request to load a web page from a server.
- **Important points:** TLS can provide confidentiality, integrity, and server authentication. HTTPS alone does not make an application secure; authorization, input handling, and correct configuration still matter.
- **Common interview questions and answers:**
  - **Q: What does TLS add to HTTP?** A: It protects the transport connection with encryption and integrity checks and can authenticate the server.
  - **Q: Does HTTPS guarantee a trustworthy website?** A: No. It protects the connection to the authenticated domain, not the site's intent or content.

## DNS

- **Definition:** The Domain Name System is a distributed naming system that maps domain names to records such as IP addresses.
- **Simple explanation:** DNS helps a client find the network address associated with a human-readable name.
- **Real-world example:** A device looks up a web domain before connecting to the server's IP address.
- **Important points:** DNS uses caching and time-to-live values; changes may not be visible everywhere immediately. DNS can return multiple record types and does not itself establish a secure application connection.
- **Common interview questions and answers:**
  - **Q: What is DNS caching?** A: Temporarily reusing a prior DNS answer according to its cache policy and TTL to reduce lookup work.
  - **Q: Does DNS translate every domain directly to one IP?** A: Not always; answers may include multiple addresses, aliases, or other record types.
