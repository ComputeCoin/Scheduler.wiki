# Scheduling Theory
The model that will be used to study and define a scheduling process will be somewhat similar to that of a queueing process.
The main difference between a queueing system and a scheduling system is in the number of servers that the system could have at any time, as well as the lack of order that occurs in the queue. To that statement I mean the following: a FIFO queue will not be a suitable choice for the reason that it is sub-optimal at the least. In order to talk more in depth about a scheduling process some definitions must be constructed.

In order to describe the process, it will be useful to define some variables that will perform some book keeping. I make the following definitions:

1. Source: 

    A collection of consumers providing inputs to the scheduling system. 

    Characteristics:

      + Interarrival Distribution
      + Maximum Size
1. Queue:
1. Service Mechanism:
1. Sink:
  
  
A scheduling system consists of two parts: queue and service mechanism. It can have two states: saturated and unsaturated.
  
Until Time t
  
A(t): Number of Consumers Arrived (between 0 and INF)
  
D(t): Number of Consumers Departed (between 0 and INF)
  
C(t): Number of Consumers in the Scheduling System (between 0 and INF)
  
C(t) = D(t) - A(t).
  
  
  
Z_in(t): Size of Resources Allocated (between negative INF and 0)
  
Z_out(t): Size of Resources Released (between 0 and INF)
  
\delta Z: Size of Resources being Used (between 0 and INF)
  
\delta Z = Z_out(t) - Z_in(t)
  
R(t): Size of Resources in Total (between 0 and INF)
  
Open(R(t)) = R(t) - \delta Z: Size of Resources Open

<html>
<head>
<script type="text/javascript" src="http://latex.codecogs.com/latexit.js"></script>
</head>
<body>
Here are my formulas
<div lang="latex">1+sin(x)^2+3</div>
<ul>
<li lang="latex">x^2+y^2+z^2</li>
<li>a^2+b^2</li>
</ul>
</body>
</html>
  
