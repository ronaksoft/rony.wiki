## Edge
Edge is the fundamental part of the Rony framework. Edge attaches all other parts of the system like Cluster, Gateway and Tunnel together.


### Cluster
Cluster handles the information about all the edge servers in the cluster. Two types of cluster is implemented. One is gossip based
and the other store based.

### Gateway
Gateway handles the communication channel between clients and edge server. Currently it supports tcpGateway which can handles
Web-socket and Http requests.

### Tunnel
Tunnel handles communication between edge servers. It is a server to server communication channel. 





# Diagram
               |----|----|----|              |----|----|----|              
Clients ------ |. G |. C |. T |              |. T |. C |. G |             
               |. A |. L |. U |============= |. U |. L |. A |
               |. T |. U |. N |              |. N |. U |. T |
               |. E |. S |. N |              |. N |. S |. E |
               |. W |. T |. E |              |. E |. T |. W |
               |. A |. E |. L |              |. L |. E |. A |
               |. Y |. R |    |              |.   |. R |. Y |
               |----|----|----|              |----|----|----|



