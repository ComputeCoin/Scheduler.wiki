# Scheduling Theory
The model that will be used to study and define a scheduling process will be somewhat similar to that of a queueing process.
The main difference between a queueing system and a scheduling system is in the number of servers that the system could have at any time, as well as the lack of order that occurs in the queue. To that statement I mean the following: a FIFO queue will not be a suitable choice for the reason that it is sub-optimal at the least. In order to talk more in depth about a scheduling process some definitions must be constructed.

In order to describe the process, it will be useful to define some variables that will perform some book keeping. I make the following definitions:

1. Source: 

    A collection of consumers providing inputs to the scheduling system. 

    Characteristics:

      + Interarrival Distribution
      + Size
1. Queue:
1. Service Mechanism:
1. Sink:
  
  
A scheduling system consists of two parts in order: queue and service mechanism.
  
A(t): Number of Consumers Having Arrived at Time t (between 0 and INF)
  
D(t): Number of Consumers Having Departed at Time t (between 0 and INF)
  
C(t): Number of Consumers Currently in the Scheduling System
  
  
C(t) = D(t) - A(t).
  
