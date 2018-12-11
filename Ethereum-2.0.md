The new version of phore (synapse) will be similar in several respects to the Ethereum 2.0 platform. 

Below is a dump of notes I've collected on Ethereum 2.0 so far.

https://github.com/ethereum/eth2.0-specs/blob/master/specs/beacon-chain.md

Core Chain on the new Ethereum 2.0 is a System Chain called the "Beacon Chain".
The beacon chain stores and manages the set of active proof-of-stake validators.
In the initial deployment phases of Ethereum 2.0 the only mechanism to become a validator is to make a fixed-size one-way ETH deposit to a registration contract on the Ethereum 1.0 PoW chain. 
Induction as a validator happens after registration transaction receipts are processed by the beacon chain and after a queuing process. 
Deregistration is either voluntary or done forcibly as a penalty for misbehavior.

The primary source of load on the beacon chain are "attestations". 
Attestations simultaneously attest to a shard block and a corresponding beacon chain block. 
A sufficient number of attestations for the same shard block create a "crosslink", confirming the shard segment up to that shard block into the beacon chain. Crosslinks also serve as infrastructure for asynchronous cross-shard communication.

Terminology
* Validator - a participant in the Casper/sharding consensus system. You can become one by depositing 32 ETH into the Casper mechanism.
* Active validator set - those validators who are currently participating, and which the Casper mechanism looks to produce and attest to blocks, crosslinks and other consensus objects.
* Committee - a (pseudo-) randomly sampled subset of the active validator set. When a committee is referred to collectively, as in "this committee attests to X", this is assumed to mean "some subset of that committee that contains enough validators that the protocol recognizes it as representing the committee".
* Proposer - the validator that creates a beacon chain block
* Attester - a validator that is part of a committee that needs to sign off on a beacon chain block while simultaneously creating a link (crosslink) to a recent shard block on a particular shard chain.
* Beacon chain - the central PoS chain that is the base of the sharding system.
* Shard chain - one of the chains on which user transactions take place and account data is stored.
* Crosslink - a set of signatures from a committee attesting to a block in a shard chain, which can be included into the beacon chain. Crosslinks are the main means by which the beacon chain "learns about" the updated state of shard chains.
* Slot - a period of SLOT_DURATION seconds, during which one proposer has the ability to create a beacon chain block and some attesters have the ability to make attestations
* Cycle - a span of slots during which all validators get exactly one chance to make an attestation
* Finalized, justified - see Casper FFG finalization here: https://arxiv.org/abs/1710.09437
* Withdrawal period - number of slots between a validator exit and the validator balance being withdrawable
* Genesis time - the Unix time of the genesis beacon chain block at slot 0