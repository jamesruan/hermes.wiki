# Peer

A Peer represent a logical unique entity that consists the system by exchanging information to each other. The entity is ACTIVE in the system when it use its Peer ID to register itself online. And un-registering or not responding for a certain period of time will make the entity INACTIVE.

# Peer ID

Peer ID is the Identity of each Peer in Hermes. It is used as a key to many associated resources.

## Format

Peer ID is simply an 160-bit length binary usually present in form of [z85](http://rfc.zeromq.org/spec:32] encoded.

## Generation

Peer ID SHOULD be generated randomly to minimize the chance of collision.

## Functions and Behaviours

Peer ID is used as key to many associated resources. It represent an unique Peer in the network. There can only be one unique Peer ID in the system at the same time. System should reject the entrance of a second identical Peer ID when the first is ACTIVE at that time.

Peer ID is registered with a [Profile ID](https://github.com/jamesruan/hermes/wiki/Profile), which servers as the key to a set of data describing the Peer's ownership.

When entering the system, a Peer ID is then associates with an [Addr ID](https://github.com/jamesruan/hermes/wiki/Addr) which represent a set of IP addresses listening by the same hermes process.