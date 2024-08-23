To realise the **specialisation of DSL**, we introduce a case study in the security domain.   
This case study that involves expressing network filtering policies compliant with the recommendations of [RFC 9288](https://www.rfc-editor.org/rfc/rfc9288).
RFCs (Request For Comment) are documents containing technical specifications and organisational notes for the Internet. RFC 9288 enumerates recommendations for the filtering of IPv6 packets based on their extension headers and their associated options.  
The recommendations in RFC 9288 are aimed at protecting different types of networks, which can be broadly categorised as: Internet Service Provider (ISP) networks, enterprise networks and laboratory networks. Those networks can be described by a set of data flows of different characteristics between devices identified by their IP addresses. 
The RFC 9288 offers specific recommendations contingent upon the device on which the policy is installed, and the data flows occurring in those networks.
For an easy overview of IPv6 packets and RFC 9288, go check the [IPv6 Cheat Sheet](https://github.com/diverse-project/5Lang_GPFL/wiki/IPv6-Cheat-Sheet)

The end-users for our case study are network experts who wish to adhere to the standards set forth in RFC 9288. These individuals possess a fundamental understanding of programming and demonstrate proficiency in using Integrated Development Environments (IDEs) and related tools.

To express policies compliant with RFC 9288 we imagined five languages:
- $GPFL$, Generic Packet Filtering Language that has already been defined in [Experience Report on the Formal Specification of a
Packet Filtering Language Using the K Framework](./drafts/Guernic_et_Duarte-Experience_Report_on_the_Formal_Specification_of_a_packet_filtering_language_using_the_K_framework.pdf).
- $L^{EHO}$, $L^{F}$, $L^{N}$, $L^{NF}$, that are specialised versions of $GPFL$ to adress the different specific aspects of the RFC 9288. These languages have been roughly draft in [Five Levels of Abstraction: Reuse-based Specialization
of DSLs for IP Header Options Filtering](./drafts/Five_Levels_of_Abstraction_Reuse-based_Specialization_of_DSLs_for_IP_Header_Options_Filtering.pdf).

## Generic Packet Filtering Language $GPFL$ ([repo](https://github.com/diverse-project/5Lang_GPFL))
Our case study starts with a generic DSL that allows to express policies that accept or drop packets depending on generic conditions related to the packet content or external information.
This DSL addresses a large domain since it is agnostic of the filtered packets and treats all packets as a basic sequence of bits without any additional structure.
This DSL is named $GPFL$ for Generic Packet Filtering Language. 
It contains concepts that are independent of any specific domain and are inspired by general-purpose imperative programming languages. It includes constructs such as assignments, conditionals, and loops. 
A policy described by $GPFL$ is composed of an initialisation sequence followed by rules for filtering. A rule can either drop or accept a packet.
The principal domain-specific concepts manipulated by this DSL are the packets, rules, conditions, and actions, which can only be dropping or accepting a packet.

In this case study, end-users will systematically define filtering policies following the recommendations of RFC 9288. Despite having a good understanding of $GPFL$, using it to define filtering policies as per RFC 9288 can be complex and time-consuming. Since packets are viewed as bit sequences in $GPFL$, it is crucial to have a clear understanding of their structure.
End-users must possess a detailed knowledge of IPv6 packet fields to describe policies in line with RFC 9288. The arrangement of extension headers in an IPv6 packet is intricate:
<p align="center">
    <img src="./img/ipv6packet.svg"> 
</p>
The type of the first extension header is encoded between bits 48 and 56 of the IPv6 packet. This first header starts at bit 321. The first 8 bits of every extension header encode the type of the following extension header. If this type has a value of 59, it indicates the absence of a subsequent extension header.
There exist twelve different types of extension headers of variable sizes, eight of which are displayed in a specific order. 
Among these twelve extension headers, two can carry around fourteen options in an arbitrary order, each with a specific structure and variable size. To filter IPv6 packets effectively using $GPFL$, end-users must be aware of the offset, length, and potential values of each field within the extension headers and options. For end-users, $GPFL$ lacks first-class entity concepts that facilitate finding a specific extension header and its associated options.

For instance, following the recommendations of the RFC 9288, end-users working on a laboratory network should allow packets that have an extension header of type [`Experimentation and Testing`](https://www.rfc-editor.org/info/rfc3692). This constraint can be expressed like that in $GPFL$: <a name="gpfl-expe-testing"></a>
```
// value of next enxtension header type
set(nextHeader, read(48, 8))
// bit of next extension header start
set(nextEhStart, 320)
iter(nextHeader != 59,
    cond(nextHeader == 253 | nextHeader == 254,$\label{lst:gpfl-fragment-headerline:first-cond}$
        set(nextHeader, read(nextEhStart, 8))
        set(nextEhStart, nextEhStart+64
            +read(nextEhStart+8, 8)*64)
    )
    cond(nextHeader == 43, drop)$\label{lst:gpfl-fragment-headerline:second-cond}$
    ... // other processing
)
accept
```
It is important to note that when writing this script, end-users have to be aware that the specific extension header can be in any position and must be found through an iteration over the extension headers contained in the packet.
This iterating process over the extension headers requires to know: that the code of the type of `Experimentation and Testing` extension headers can be either 253 or 254; where to find the type of the next extension header; and the length of the current extension header (if it is not the one looked for) in order to skip it.

## Packet filtering Language based on Extension Header and Options $L^{EHO}$ ([repo](https://github.com/diverse-project/5Lang_Leho))

To work specifically with RFC 9288 recommendations, another DSL with a distinct abstraction is introduced. It is called $L^{EHO}$ for Extension Header and Options language. 
$L^{EHO}$  enables the definition of policies solely based on the values of particular IPv6 fields. As for $GPFL$, $L^{EHO}$ manipulates the concepts of packets, rules, and actions. $L^{EHO}$ ease the task of manipulating IPv6 packets thanks to the availability of first-class entities and associated concepts corresponding to each existing extension headers and options.
For instance, [the policy expressed in $GPFL$ above](#gpfl-expe-testing) is directly expressed with the keyword `experimentation-testing` in $L^{EHO}$: <a name="leho-expe-testing"></a>
```
allow experimentation-testing
drop routing-header
``` 
To illustrate the benefits of $L^{EHO}$ for end-users, a simple policy following the default recommendations of RFC 9288 written in $GPFL$ takes about 130 lines ([source](https://github.com/diverse-project/5Lang\_GPFL/blob/gpfl/example/IPv6-RFC9288/default.gpfl)), while the same policy in $L^{EHO}$ only takes about 60 lines ([source](https://github.com/diverse-project/5Lang\_Leho/blob/main/example/Default\_RFC9288/default.leho)). It can be observed that $GPFL$ offers significant flexibility and covers a wide scope for defining policies for packet filtering, but it requires a deep understanding of the packet structure.
For the subdomain of filtering packets according to the recommendations of RFC 9288, $L^{EHO}$ is more suitable than $GPFL$. With $L^{EHO}$, precise knowledge of the IPv6 packet structure is not required; familiarity with RFC 9288 is sufficient. Additionally, the concrete syntax of $GPFL$ is more difficult to grasp. When end-users work in line with RFC 9288, having a DSL specifically tailored to this subdomain, such as $L^{EHO}$, simplifies their task.

## Packet filtering Language based on Flows $L^{F}$

Different networks have different types of data flows. And some recommendations provided in RFC 9288 depend on the type of data flows occurring in the network.
To facilitate the expression of filtering policies dependent on data flows inside the network, we introduce a DSL with a different level of abstraction called $L^{F}$ (packet filtering Language based on Flows).
RFC 9288 contains information about which extension headers to expect, and therefore allow, depending on the type of data flows occurring in the network.
$L^{F}$ allows the specification of policies based on the definition of data flows occurring in the network. $L^{F}$ performs extension header filtering implicitly and strictly follows the recommendations of RFC 9288. Consequently, users do not need as much detailed knowledge of RFC 9288 as required by $L^{EHO}$.

To illustrate, [`jumbograms`](https://en.wikipedia.org/wiki/Jumbo_frame) are packets whose size are bigger than the standard maximum size of ethernet packets. They are not part of the official standard and RFC 9288 recommends to drop them by default. In IPv6, such packets are identified by activating the `jumbo-payload` of the `hop-by-hop` extension header.  
Using $L^{EHO}$, to allow such packets between two subnetworks (in that case, from the subnetwork `2001:db8:abcd:0012::/64` to the subnetwork `2001:db8:abcd:0013::/64`) the following rule has to be provided:
```
allow hop-by-hop 
    where option=jumbo-payload
    from 2001:db8:abcd:0012::/64 
    to 2001:db8:abcd:0013::/64 
```
But in $L^{F}$ this knowledge about `jumbograms` is abstracted, only the data flow type has to be declared:
```
there is some jumbograms flows
from 2001:db8:abcd:0012::/64 
to 2001:db8:abcd:0013::/64
```

## Packet filtering based on network type $L^{N}$

RFC 9288 recommends a default filtering policy for different types of networks that can be roughly categorised into ISP, lab, or enterprise networks. $L^{N}$, for packet filtering Language based on Networks types, allows end-users to express their filtering policies directly by describing the type of their network. $L^{N}$
introduces network type as an explicit concept that can be directly manipulated while keeping the abstract concept of packets and actions of $GPFL$ and $L^{EHO}$.

For instance, when working on a laboratory network whose filtering is compliant with RFC 9288, packets with an extension header of type `Experimentation and Testing` are accepted. But packets containing extension headers of type `Hop by Hop` with `Jumbo Payload` option are dropped by default.
It can be described in $L^{EHO}$ with this script: <a name="leho-expe-testing-f"></a>
```
allow experimentation-testing 
discard hop-by-hop
        where option=jumbo-payload
```
But $L^{N}$ only requires to know the network type. <a name="ln-lab"></a>
```
my network is a lab intermediate system
```
All the filtering will be done implicitly following the recommendation of the RFC 9288 as described in [the script written in $L^{EHO}$](#leho-expe-testing-f).

## Packet filtering Language based on Networks and interrelated Flows $L^{NF}$

When declaring a filtering policy with $L^{N}$, only the type of network is explicitly declared and $L^{N}$'s semantics assumes the network only contains data flows commonly encountered in such type of network. When declaring a filtering policy with $L^{F}$, all data flows encountered in the network have to be explicitly declared, even the commonly encountered ones.  
$L^{NF}$ is a DSL that facilitate the expression of filtering policies for networks that differ slightly from networks of the same type.
Keeping the abstract concepts of packets and actions from $GPFL$ and $L^{EHO}$, $L^{NF}$ mixes the concepts of data flow from $L^{F}$ and network from $L^{N}$.

For instance, when working on a laboratory network as in the [$L^{N}$ script above](#ln-lab), following the RFC 9288, packets with `jumbograms` data flow type, are dropped. But when the end-users wants to differ from the RFC 9288 and allow `jumbograms` data flow type on a lab network, they use $L^{NF}$:
```
my network is a lab intermediate system 
but there is jumbograms flows
    from 2001:db8:abcd:0012::/64 
    to 2001:db8:abcd:0013::/64
```
The keyword `but` allows amending the default policy with the desired specificities of the network.

## Relationship between the packet filtering DSLs

The DSLs described in this case study cover different scopes and different means to achieve similar effects.
$GPFL$ addresses any type of filtering on any type of packet. $L^{EHO}$ focuses on filtering IPv6 packets based on their extension headers and options, allowing the expression of a subset of the filtering policies expressible using $GPFL$.

The set of $GPFL$'s programs and $L^{EHO}$'s programs are distinct. However, it is possible to construct semantic domains (for example, relations mapping input packet sequences to output packet sequences) that can be used as codomain for the definition of both $GPFL$'s and $L^{EHO}$'s (denotational) semantics. For such semantics, the range of $L^{EHO}$'s semantics are a subset of the range of $GPFL$'s semantics that use the same codomain. For every $L^{EHO}$ program, there is at least an equivalent $GPFL$ program that has the exact same semantics image.

Similarly, $L^{F}$ and $L^{N}$ share a comparable relationship with $L^{EHO}$ and $GPFL$. The denotational semantics range of $L^{F}$ and $L^{N}$ are subsets of the denotational semantics range of $L^{EHO}$ (for semantics using the same codomain), and by transitivity of the denotational semantics range of $GPFL$.

$L^{NF}$ also share a comparable relationship with its predecessors. The denotational semantics range of $L^{NF}$ is a subset of the denotational semantics range of $L^{EHO}$. However, even so $L^{NF}$ can be described in relationship with $L^{F}$ and $L^{N}$, it is the denotational semantics range of $L^{F}$ and $L^{N}$ that are subsets of the denotational semantics range of $L^{NF}$.

The order of definition of the different DSLs do not presume of the relationship of their denotational semantics range. However, their denotational semantics range are all subsets of the denotational semantics range of the initial DSL, $GPFL$.

<p align="center">
    <img src="./img/5lang.svg"> 
</p>

This characteristics is assumed to be an identifying characteristics of the type of set of DSLs whose development the proposed approach tackles.
