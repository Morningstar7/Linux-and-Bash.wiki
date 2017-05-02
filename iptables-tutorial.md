# IPtables

Iptables is a command-line firewall utility that uses policy chains to allow or block traffic. When a connection tries to establish itself on a system, iptables looks for a rule in its list to match it to. If it doesn’t find one, it resorts to the default action.

iptables almost always comes pre-installed on any Linux distribution. To update/install it, just retrieve the iptables package:

`sudo apt-get install iptables`

There are GUI alternatives to iptables like Firestarter. 

### Caution

Configuring iptables rules has to be done very carefully, particularly when SSH-ing a server because one wrong command can permanently lock a user out until it’s manually fixed at the physical machine.

## Type of chains

iptables uses three different chains: input, forward, and output.

**Input** – This chain is used to control the behavior for incoming connections. For example, if a user attempts to SSH into a PC/server, iptables will attempt to match the IP address and port to a rule in the input chain.

**Forward** – This chain is used for incoming connections that aren’t actually being delivered locally (e.g. a router). Unless when doing some kind of routing, NATing, or something else that requires forwarding, this chain is not used. 

There’s one sure-fire way to check whether or not a system uses/needs the forward chain:

`iptables -L -v`

![](https://www.howtogeek.com/wp-content/uploads/2013/12/x2-packets-processed.jpg.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.lkpdv2BXzd.jpg)

The screenshot above is of a server that’s been running for a few weeks and has no restrictions on incoming or outgoing connections. As you can see, the input chain has processed 11GB of packets and the output chain has processed 17GB. The forward chain, on the other hand, has not needed to process a single packet. This is because the server isn’t doing any kind of forwarding or being used as a pass-through device.

**Output** – This chain is used for outgoing connections. For example, when trying to ping a website, iptables will check its output chain to see what the rules are regarding ping and the website before making a decision to allow or deny the connection attempt.

#### The caveat

Even though pinging an external host seems like something that would only need to traverse the output chain,  to return the data, the input chain will be used as well. When using iptables to lock down a system, lot of protocols will require two-way communication, so both the input and output chains will need to be configured properly. SSH is a common protocol that people forget to allow on both chains.

## Policy chain default behavior

To see what policy chains are currently configured to do with unmatched traffic, run the iptables -L command.

![](https://www.howtogeek.com/wp-content/uploads/2013/12/x3-policy-setting.jpg.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.Ne1qDs16-5.jpg)

The grep command has been used to give us cleaner output. In that screenshot, chains are currently figured to accept traffic.

A system is often wanted to accept connections by default.  Unless the policy chain rules have been changed previously, this setting should already be configured. Either way, here’s the command to accept connections by default:

`iptables --policy INPUT ACCEPT`      
`iptables --policy OUTPUT ACCEPT`    
`iptables --policy FORWARD ACCEPT`    

By defaulting to the accept rule, iptables can be used to deny specific IP addresses or port numbers, while continuing to accept all other connections.

If all connections are wanted to be denied, it can be manually specified which ones are allowed to connect by changing the default policy of the chains to drop. Doing this would probably only be useful for servers that contain sensitive information and only ever have the same IP addresses connect to them.

`iptables --policy INPUT DROP`   
`iptables --policy OUTPUT DROP`   
`iptables --policy FORWARD DROP`   

## Connection-specific Responses

With default chain policies configured, it's possible to start adding rules to iptables so it knows what to do when it encounters a connection from or to a particular IP address or port. Three most basic and commonly used “responses” are:

Accept – Allow the connection.

Drop – Drop the connection, act like it never happened. This is best if the source is wanted to do not realize the system exists.

Reject – Don’t allow the connection, but send back an error.  This is best if the source is wanted to do not connect the system but sending back an answer 

The best way to show the difference between these three rules is to show what it looks like when a PC tries to ping a Linux machine with iptables configured for each one of these settings.

Allowing the connection:

![](https://www.howtogeek.com/wp-content/uploads/2013/12/x4-accept.jpg.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.E2afOl3o8e.jpg)

Dropping the connection:

![](https://www.howtogeek.com/wp-content/uploads/2013/12/x5-drop.jpg.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.Uof__pKlOA.jpg)

Rejecting the connection:

![](https://www.howtogeek.com/wp-content/uploads/2013/12/x6-reject.jpg.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.YL4kKYH9yJ.jpg)

## Allowing or Blocking Specific Connections

With policy chains configured, it's now possible to configure iptables to allow or block specific addresses, address ranges, and ports. In these examples, connections are set to DROP, but can be switched to ACCEPT or REJECT, depending on needs and how policy chains are configured.

Note: In these examples, iptables -A it's used to append rules to the existing chain. iptables starts at the top of its list and goes through each rule until it finds one that it matches. If there's need to insert a rule above another, it's possible to use iptables -I [chain] [number] to specify the number it should be in the list.

### Connections from a single IP address

This example shows how to block all connections from the IP address 10.10.10.10.

`iptables -A INPUT -s 10.10.10.10 -j DROP`

In this example: 

* -A specifies the command to append rules to the existing chain   
* -s specifies the source
* -j specified the target rule




### Connections from a range of IP addresses

This example shows how to block all of the IP addresses in the 10.10.10.0/24 network range. You can use a netmask or standard slash notation to specify the range of IP addresses.

`iptables -A INPUT -s 10.10.10.0/24 -j DROP`

or

`iptables -A INPUT -s 10.10.10.0/255.255.255.0 -j DROP`

### Connections to a specific port

This example shows how to block SSH connections from 10.10.10.10.

`iptables -A INPUT -p tcp --dport ssh -s 10.10.10.10 -j DROP`

“ssh” can be replaced with any protocol or port number. The -p tcp part of the code tells iptables what kind of connection the protocol uses.  If a protocol that uses UDP it's wanted to be blocked, rather than TCP, then -p udp would be necessary instead.

This example shows how to block SSH connections from any IP address.

`iptables -A INPUT -p tcp --dport ssh -j DROP`

## Connection States

As we mentioned earlier, a lot of protocols are going to require two-way communication. For example,if SSH are wanted to be allowed to the system, the input and output chains are going to need a rule added to them. But, what if only SSH coming into your system are wanted to be allowed? Won’t adding a rule to the output chain also allow outgoing SSH attempts?

That’s where connection states come in, which provide the capability to allow two way communication but only allow one way connections to be established. In this example, SSH connections FROM 10.10.10.10 are permitted, but SSH connections TO 10.10.10.10 are not. However, the system is permitted to send back information over SSH as long as the session has already been established, which makes SSH communication possible between these two hosts.

`iptables -A INPUT -p tcp --dport ssh -s 10.10.10.10 -m state --state NEW,ESTABLISHED -j ACCEPT`

`iptables -A OUTPUT -p tcp --sport 22 -d 10.10.10.10 -m state --state ESTABLISHED -j ACCEPT`

### Saving Changes

The changes that are made to iptables rules will be scrapped the next time that the iptables service gets restarted unless a command to save the changes is executed.  This command can differ depending on the distribution:

Ubuntu:

`sudo /sbin/iptables-save`

Red Hat / CentOS:

`/sbin/service iptables save`

Or

`/etc/init.d/iptables save`

## Other Commands

List the currently configured iptables rules:

`iptables -L`

Adding the -v option will provide packet and byte information, and adding -n will list everything numerically. In other words – hostnames, protocols, and networks are listed as numbers.

To clear all the currently configured rules, it's possible to issue the flush command.

`iptables -F`