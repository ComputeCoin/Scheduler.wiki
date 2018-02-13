# Scheduling Theory
The model that will be used to study and define a scheduling process will be somewhat similar to that of a queueing process.
The main difference between a queueing system and a scheduling system is in the number of servers that the system could have at any time, as well as the lack of order that occurs in the queue. To that statement I mean the following: a FIFO queue will not be a suitable choice for the reason that it is sub-optimal at the least. In order to talk more in depth about a scheduling process some definitions must be constructed.

In order to describe the process, it will be useful to define some variables that will perform some book keeping. I make the following definitions:
* #### Requirement: 
    * Definition:
      + A requirement on <img align="bottom" src="https://latex.codecogs.com/svg.latex?$\displaystyle{X}$"/> is a Boolean function <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p:X\rightarrow{\mathbb{B}}}$"/>, where <img align="bottom" src="https://latex.codecogs.com/svg.latex?$\displaystyle{X}$"/> is a set and <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle\mathbb{B}=\{True,\,False\}$"/>.
      + A requirement operator on <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{X}$"/> is a set mapping <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{Req:X\rightarrow{2^X}}$"/>, where <img align="bottom" src="https://latex.codecogs.com/svg.latex?$\displaystyle{X}$"/> is a set, <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{Req_p(X):=\{x\in{X}\:|\:p(x)\}\subset{X}}$"/>.
    * Properties:
      + (1) Given a requirement <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p(x)=p_1(x)\wedge{p_2(x)}:=p_1(x)\cdot{p_2(x)}}$"/>, <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{Req_p(X)=Req_p_1(X)\cap{Req_p_2(X)}}$"/>.
      + (2) Given a requirement <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p(X\times{Y})=p_1(X)\cdot{p_2(Y)}}$"/>, <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{Req_p(X\times{Y})=Req_p_1(X)\times{Req_p_2(Y)}}$"/>. In this case, <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p(X)}$"/> is a separable requirement.
      + (3) Given any requirement <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p(X\times{Y})}$"/>, it can be written as <img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle{p(X\times{Y})=p_1(X)\cdot{p_2(Y)}}$"/>

* #### Specification:
    * Definition:
      + A specification, s, is a pair (X, L) where X is a set, and L is a set of requirements over X. 
      + A specification over a set X, Spec(X), can be denoted as the following.
      + <img align="center" src="https://latex.codecogs.com/svg.latex?$\bigcap{Req_{c}(X)}$"/>
* #### Consumer:
* #### Resource:
* #### Server:
* #### Queue:
* #### Service Mechanism:
* #### Scheduling System:
    * Saturated Scheduling System
    * Unsaturated Scheduling System
  
* #### Source: 
    * Definition:
      + A collection of consumers providing inputs to the scheduling system. 

    * Characteristics:

      + Interarrival Distribution (M=exponential, L=erlang)
      + Maximum Size
    * Variables:
      + <img align="center" src="https://latex.codecogs.com/svg.latex?$A(t)$"/>
  

 
* #### Sink: 
  
  
A scheduling system consists of two parts: queue and service mechanism. It can have two states: saturated and unsaturated.
  
Until Time t
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$A(t)$"/>: Number of Consumers Arrived (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$D(t)$"/>: Number of Consumers Departed (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$C(t)$"/>: Number of Consumers in the Scheduling System (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$C(t)=A(t)-D(t)$"/>
  
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$G(t)$"/>: Number of Consumers being Served (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$Z_{in}(t)$"/>: Size of Resources Allocated (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\leqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$Z_{out}(t)$"/>: Size of Resources Released (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$\bigtriangleup{Z(t)}$"/>: Size of Resources being Used (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$\bigtriangleup{Z(t)}=Z_{out}(t)-Z_{in}(t)$"/>
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$R(t)$"/>: Size of Resources in Total (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$Open(R(t))$"/>: Size of Resources Open (<img align="center" src="https://latex.codecogs.com/svg.latex?$\in\mathbb{Z}_{\geqslant}_{0}$"/>)
  
<img align="center" src="https://latex.codecogs.com/svg.latex?$Open(R(t))=R(t)-\bigtriangleup{Z(t)}$"/>
  
A consumer c is a 3-tuple (k, Spec, t), where k is the size of its required resources, Spec is the specification for such resources, and t is its expected maximum run time.<br />
   
<img align="center" src="https://latex.codecogs.com/svg.latex?$\psi(x):=(\psi_i(x))_{i=1}^n$"/><br />

<img align="center" src="https://latex.codecogs.com/svg.latex?$\psi:X\rightarrow\prod_{i=1}^nX_i$"/><br />

<img align="center" src="https://latex.codecogs.com/svg.latex?$s\,:\,X\rightarrow\prod_{i=1}^nX_i$"/><br />



<img align="center" src="https://latex.codecogs.com/svg.latex?$\displaystyle\quad$"/><br />