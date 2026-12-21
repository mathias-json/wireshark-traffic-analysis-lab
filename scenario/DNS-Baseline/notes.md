# LAB-001: DNS Basline

- Non existent domains return as 'No such name' from the resolver
- Valid lookups resolve cleanly

## Evidence

![ns lookup test](screenshots/nslookup-test.png)
*Caption: dns resolve commands*

![Existing Domain Test](screenshots/nslookup-for-example.com.png)
![Non Existing Domain Test](screenshots/nslookup-for-exampledoesnotexist.com.png)
![Resolver Round-Trip Timing](screenshots/mulitple-queries-to-dns-server.png)

### Analysis

_This cyber security project is going to create a local packet-capture lab environment where I will generate network activity and inspect what is occurring through wireshark. I will document any IoCs and risks of potential exposure and come up with solutions to what I may come across._

_The first tasks here for me is to see how a dns resolution behaves in comparison to a failed lookup; I opened PowerShell to begin with:_

> nslookup example.com\
> nslookup exampledoesnotexist.com

_From the Wireshark, we are recording the network’s dns server response to our request for both these sites._

_After the query, the ‘example.com’ returns an answer from the AAAA record for the ipv6 address of the site; it shows my computer’s source address within the private network and sends this request to the dns server at the destination address, and the vice versa changes between the source and the destination for me to get a response back through the CLI; what I also notice along the source and destination are the ports 53 and a dynamic port used for a return._

_With the other site that does not exist however, I receive a response back from the dns server that informs me there is no such name in any record the resolve the domain name to an ip address; there are also multiple attempts to try and resolve the domain, however the dns is unable to find it in the record._