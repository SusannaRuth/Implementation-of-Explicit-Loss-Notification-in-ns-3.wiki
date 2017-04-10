# This is a wiki for Assignment #FP4 in CS821

## Weekly progress

### Week 1 (March 07 - 13, 2017)

- Created github repository and pushed ns-3 code to the repository.
- Read about ELN in the link provided in the assignment.
- Went through tcp.cc in ns-2 and found the place where ELN bit is being checked. 

### Week 2 (March 14 - 20, 2017)

- Found out the code section (in snoop.cc) which will set the ELN bit according to the reason for packet loss in ns-2.
- Read the recv method which receives the packet from either Transport layer or Network and calls the appropriate function based on whether it is a data packet or an ack packet.
- Went through the snoop_data method which is called if the packet is a TCP packet. It keeps track of the list of holes in the sequence numbers and calls snoop_insert to cache the packets.
- Going through the rest of the implementation and setting of ELN bit.

### Week 3 (March 21 - 27, 2017)

- Went through the remaining functions in snoop.cc. The main functionality is implemented in the functions:
  - snoop_wless_data: It is called when a TCP packet arrives from the mobile node connected via wireless medium. It keeps track of holes in the transmission.
  - snoop_ack: It is called when the ACK arrives from the wired link. It checks for duplicate ACK and decides whether to retransmit the packet from the snoop cache and suppress the ACK or to propagate it.
  - snoop_wired_ack: It is called when the ACK is being sent to the mobile node. It checks the list of holes and clears the acknowledged data. It sets the ELN bit when the sequence number of the ACK corresponds to a hole.
- Started mapping snoop.h to ns-3. Looking into the ns-3 class corresponding to LL class in ns-2 that needs to be inherited.

### Week 4 (March 28 - April 03, 2017)

- Mapped the following methods from ns-2 to ns-3:
  - SnoopWiredAck ()
  - SnoopWlessData ()
  - SnoopAck ()
  - SavePacket ()
  - SnoopInsert ()
  - HandlePacket ()
  - WlReset ()
  - Implemented all the SnoopHeader methods.
- Looking into how to get the interface queue length, how the send and receive methods in net-device are called.
- Working on mapping the other functions.

### Week 5 (April 04 - April 10, 2017)

- Implemented Callbacks and Timers
- Mapped methods from ns-2 to ns-3 except for snoopData()
- Looking into the setting of ELN bit and adding hooks in  wifi-net-device.cc
  