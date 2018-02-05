# Scheduling Theory
The model that will be used to study and define a scheduling process will be somewhat similar to that of a queueing process.
The main difference between a queueing system and a scheduling system is in the number of servers that the system could have at any time, as well as the lack of order that occurs in the queue. To that statement I mean the following: a FIFO queue will not be a suitable choice for the reason that it is sub-optimal at the least. In order to talk more in depth about a scheduling process some definitions must be constructed.

In order to describe the process, it will be useful to define some variables that will perform some book keeping. I make the following definitions:
* #### Requirement: 
* #### Specification:
    * Definition:
      + A specification, s, is a pair (X, L) where X is a set, and L is a set of requirements over X. 
      + A specification over a set X, Spec(X), can be denoted as the following.
      + <img src="https://latex.codecogs.com/svg.latex?$\bigcap{Req_{c}(X)}$"/>
        
* #### Resource:
* #### Consumer:
* #### Scheduling System:
* #### Source: 
    * Definition:
      + A collection of consumers providing inputs to the scheduling system. 

    * Characteristics:

      + Interarrival Distribution (M=exponential, L=erlang)
      + Maximum Size
    * Variables:
      + <img src="https://latex.codecogs.com/svg.latex?$A(t)$"/>
  
* #### Queue: 
* #### Service Mechanism: 
* #### Sink: 
  
  
A scheduling system consists of two parts: queue and service mechanism. It can have two states: saturated and unsaturated.
  
Until Time t
  
<img src="https://latex.codecogs.com/svg.latex?$A(t)$" align="middle"/>: Number of Consumers Arrived (<img src="https://latex.codecogs.com/svg.latex?$\in\mathbb{N}_{\geqslant}_{0}$"/>)
  
<img src="https://latex.codecogs.com/svg.latex?$D(t)$"/>: Number of Consumers Departed (between 0 and INF)
  
<img src="https://latex.codecogs.com/svg.latex?$C(t)$"/>: Number of Consumers in the Scheduling System (between 0 and INF)
  
<img src="https://latex.codecogs.com/svg.latex?$C(t)=A(t)-D(t)$"/>
  
G(t): Number of Consumers being Served (between 0 and INF)
  
Z_in(t): Size of Resources Allocated (between negative INF and 0)
  
Z_out(t): Size of Resources Released (between 0 and INF)
  
\delta Z: Size of Resources being Used (between 0 and INF)
  
\delta Z = Z_out(t) - Z_in(t)
  
R(t): Size of Resources in Total (between 0 and INF)
  
Open(R(t)) = R(t) - \delta Z: Size of Resources Open
  
<img src="https://latex.codecogs.com/svg.latex?\Large&space;x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />
  
<a href="https://www.codecogs.com/eqnedit.php?latex=$A(t)$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A(t)$" title="$A(t)$" /></a>
  
<div style="float:left">
![](https://latex.codecogs.com/svg.latex?$A(t)$)afwfwefwa
</div>