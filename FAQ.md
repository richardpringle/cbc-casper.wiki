# CBC Casper FAQ
## What is correct-by-construction (CBC) Casper?
CBC Casper is a method for "deriving" [consensus protocols](https://en.wikipedia.org/wiki/Consensus_(computer_science)). Using this method, a family of protocols have been created that enjoys a variety of benefits over traditional consensus protocols. These benefits include:

- A relatively simple (and shared!) [consensus safety proof](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf)!
2. The absence of an "in-protocol" finality threshold.
3. The ability to make tradeoffs between number of nodes, network overhead, and latency to finality.
4. Theoretically optimal network overhead (in the certain cases).

We will explore these benefits (and tradeoffs) throughout the rest of this FAQ!

## What is a "consensus protocol"?
Imagine you are the owner of ten computers, and you want these computers to agree on a random number between 1 and 100. The computers aren't very reliable, so you want to make sure that if some act unexpectedly (or totally crash) the remaining computers will still be able to agree on a value.

How can you make sure that all non-faulty computers will agree on the same value? This is the fundamental problem of consensus - or getting independent nodes to decide on the same "output."

To be considered interesting, a consensus protocol must satisfy a variety of properties. For example, we can't just hardcode every single computer to pick the number "1" (that's too simple), so we only consider non-trivial protocols where nodes must communicate in order to coordinate their choice.

Furthermore, we want to make sure that any two nodes who decide on a number will decide on the same number (e.g. it's no good if one computer decides "11" and another decides "12"). We call any consensus protocol that satisfies this "safe." That is, a consensus protocol is “safe” (in some context) if it is impossible for two (protocol-following) nodes to make different decisions (in said context).

This definition is littered with the word “context” because consensus protocols may fail to be safe in the context of unpredictable network message delays and nodes crashing or misbehaving. For example, if all but one of your computers fail, it may be impossible for this lonely computer to decide on a number :(.

Note that the "output" of a consensus protocol is not limited to a single number. It could be a bit, a number, or even an ordered set of transactions or logs, which hopefully helps you understand why we are interested in these protocols in the first place.

## Hold up. Isn't CBC Casper just a Proof of Stake (PoS) consensus protocol for a blockchain?

While CBC Casper research started as an exploration of Proof of Stake consensus protocols for public blockchains, it has evolved into a more general branch of research. Currently, there are a six consensus protocols that exist in the CBC family:

1. Casper the Friendly Binary Consensus Protocol: agree on _0_ or _1_
2. Casper the Friendly Ordinal Consensus Protocol: agree on an integer
3. Casper the Friendly List Ordering Protocol: agree on the ordering of a list
4. Casper the Friendly GHOST Protocol: agree on a blockchain
5. Casper the Friendly Concurrent Schedule Replication Protocol: agree on a concurrent schedule
6. Casper the Friendly Sharded Blockchain: agree on a blockchain with multiple shards.

Casper the Friendly GHOST (Casper TFG) can be parameterized as a Proof of Stake consensus protocol for a public blockchain, while the other consensus protocols listed above may be appropriate for other situations.

## Wait, what's Proof of Stake?
In general, Proof of Stake (PoS) is a proposed replacement for [Proof of Work](https://en.bitcoin.it/wiki/Proof_of_work), the consensus algorithm that most public blockchains (Bitcoin, Ethereum) use today.

You can read a great FAQ about PoS [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ), which will hopefully convince you of the relative benefits of PoS. We will expand on these benefits throughout the rest of this FAQ.

## How does Casper the Friendly GHOST (TFG) relate to other branches of Ethereum PoS research?
The other main branch of Ethereum PoS research is Casper the Friendly Finality Gadget ([Casper FFG](https://ethresear.ch/t/casper-ffg-with-one-message-type-and-simpler-fork-choice-rule/103)). Both Casper TFG and Casper FFG are both PoS consensus protocols for public blockchains. However, the two protocols approach this in dramatically different ways.

Casper FFG is designed as an overlay to an existing PoW blockchain (or any chain with some "block proposal mechanism"). There are _epochs_ of some specified length (currently, 50 blocks) during which validators "vote" on the chain that they believe to be the canonical one. When two consecutive epochs achieve >2/3 votes-by-weight, the first of these epochs is "finalized". This approach is inspired by existing BFT consensus algorithms such as [PBFT](http://pmg.csail.mit.edu/papers/osdi99.pdf) and [Tendermint](https://tendermint.com/static/docs/tendermint.pdf), but FFG is simpler in that it only requires one message type (a vote). You can read more about Casper FFG [here](https://ethresear.ch/t/casper-ffg-with-one-message-type-and-simpler-fork-choice-rule/103/40).

Casper TFG is a much more dramatic overhaul to blockchain consensus and cannot be layered on top of an existing PoW chain. Fundamentally, it differs from FFG because the blocks themselves become the votes. Along with this, there is no concept of an epoch; validators make, send and receive blocks while detecting "finality" on blocks further back in the chain.

As a result of these differences, the finality gadget is much easier to implement on the existing Ethereum chain, and so will likely be the first PoS protocol used by Ethereum. In the future, the two branches of research will continue to inform each other as PoS continues to evolve and improve.

## What is a decision? How do decisions relate to PoS consensus protocols?

Let's return to our previous example with ten computers attempting to come to consensus on a number between 1 and 100. In traditional consensus literature, at the end of the consensus protocol's execution (if things go well), protocol-following nodes decide on the output of the consensus algorithm. For example, our ten computers could end the protocol with a decision on the value "76".

If you're coming from the current public blockchain world, the concept of a decision might seem strange. After all, for all PoW blockchains that exist today, explicit decisions like this aren't made; instead of permanently deciding that some block will be at some height, blocks become increasingly safe as new blocks are built on-top of them, but if some higher-work chain is seen at any point in the future, this block may be reverted. Thus, instead of ever making explicit decisions about what the value of the consensus is, nodes in PoW-land maintain an "estimate" of what they think the value of consensus is that gets more sure over time.

However, the PoS protocols we discuss here (both CBC Casper and Casper FFG) attempt to give nodes the ability to make decisions on blocks. Furthermore, these decisions are "safe", in that it is impossible for two protocol-following nodes to make conflicting decisions in some contexts.

## Wait, making decisions on blocks? Are you talking about adding developer checkpoints?

Nope! Casper PoS protocols give nodes the ability to make decisions on blocks just by looking at the messages they have seen from other nodes. No developer checkpoints are necessary!

## How do estimates and decisions relate to the CBC Casper consensus safety proof? Also, what's a consensus safety proof?
A consensus safety proof, unsurprisingly, is what lets us call CBC Casper consensus protocols "safe." That is, it is a proof that protocol-following nodes will make the same correct decision (in some context).

There are two interesting aspects of the CBC Casper safety proof: first, it's very simple (compared to something like [Paxos](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)); second, this same proof is shared by every single protocol that is derived using the CBC Casper method. Here, we're going to work through the proof without any notation, but if you want a much-more-formal version, you can check out the [Abstract CBC Casper Paper](https://github.com/ethereum/research/blob/master/papers/cbc-consensus/AbstractCBC.pdf).

Here is a very rough outline of the safety proof:

# NOTE: This is the old version of the proof. Will be updating soon :D

1. Every validator maintains a set of message they have seen. This is called a "view" or "protocol state."
2. A validator can use an "estimator" to make an estimate about the current value of the consensus, based on their current protocol state (or set of estimates they've seen). For example, in binary consensus, the estimator would return a "0" or "1". In blockchain consensus, the estimator would say "the canonical blockchain is made up of block 0xaf42b...".
3. Now, we define "estimate safety". An estimate is safe in a protocol state if it will be the estimate for any future protocol state. For example in binary consensus, if a validator can say "My estimate is 1, and no matter what messages I receive from other validators in the future, my estimate will be 1", then the estimate "1" is safe.

To complete the proof, we can show that making a decision on a safe estimate is consensus safe. That is, if validator 1 detects their estimate _e1_ is safe and validator 2 detects that their estimate _e2_ is safe, it must be that _e1_, _e2_ do not conflict with each other. For example, in binary consensus, it should be impossible for one validator to detect safety on "1" while another detects safety on "0."

To show that estimate safety leads to consensus safety is fairly straight forward. First, notice that we can construct a future-protocol state that both validators share by having each of them share all the messages they've seen with the other. By the definition of estimate safety, the estimate in the protocol state must be the same as both of their previous estimates. As one protocol state cannot have two conflicting estimates, thus these two validators must have not had conflicting estimates when they detected estimate safety!

## Wait, what about faulty validators?

In the above safety proof, we left out any mention of faulty nodes or validators. However, nodes crashing or acting in unexpected ways may make it impossible for other nodes to make a decision at the end of the protocols execution, or lead to different nodes making conflicting decisions. As we are interested in creating a fault tolerant algorithm, we have to make sure that our safety proof can handle these faults.

First, let us define the three main types of faults we have to worry about in CBC:  crash faults, invalid messages, and equivocation.

Crash faults are fairly self explanatory and occur when a node stops making messages. We don't have to worry about these faults in our safety proof, because although crashed nodes may make it impossible for other nodes to make decisions, they can clearly not cause different nodes to make different decisions.

Nodes generating invalid messages is also a fairly easy, but broad, class of faults to understand. For example, if we are running a CBC Casper binary consensus protocol (where nodes are coming to consensus on either a _0_ or _1_), if a node makes a message the estimate _2_, this is clearly invalid. There are other types of invalid messages that are more interesting than the above example that we will expand on later in the FAQ.

Equivocation is probably the most interesting of the possible faults. Essentially, a node is equivocating if it's running two copies of the consensus protocol that are unaware of each other, at the same time. For example, if a validator simultaneously makes two messages, one with an estimate of _0_ and another the estimate _1_ (where neither message acknowledges the existence of the other message), we say this validator is equivocating. Clearly, this type of behavior is bad when we are trying to get nodes to come to agreement on a value.

## How does the safety proof work with these faulty validators?

Now that we are equipped with knowledge about what faulty validators actually look like, we can talk about how we handle them in the safety proof.

Recall in the last step of the safety proof, when we said that two validators who both detected estimate safety had the same estimate, as we knew they shared a common future protocol state that must have this estimate as well (by the definition of estimate safety).

Thus, to handle faults in the safety proof, we simply add a condition that some set of messages ceases to be a valid protocol state if it contains greater than some number of invalid messages or equivocations. Thus, nodes are assured they will make the same decisions if the common future that they share contains less than some number of faults.

For more detail on the above, check out the [Casper TFG specification](https://github.com/ethereum/research/blob/master/papers/CasperTFG/CasperTFG.pdf).


## How do validators actually detect estimate safety?
In the above safety proof, we said that validators could make decisions on estimates that are safe. Thus, to complete the specification of our CBC Casper protocols, we must give validators a technique for detecting when their estimates are safe, so they can make decisions!

We do this by specifying a variety of "safety oracles" for validators to use. Safety oracles take as input a protocol state and some estimate, and return true if the estimate is safe in that protocol state and false otherwise. There are multiple oracles as some may be better suited for different situations (e.g. on resource-constrained devices).

Furthermore, some of the oracles described below can explicitly calculate the "minimum amount of safety" that an estimate has.


## What safety oracles exist today?
Currently, there are three safety oracles that exist in the proof of concept codebase.


### [Adversary Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/adversary_oracle.py)
Given a protocol state and some estimate, the adversary oracle creates models of all other validators in the network and simulates these validators conspiring to change this estimate.

If it can simulate some protocol execution that leads to this estimate changing, then the attack has succeed, and the oracle will return false, as the estimate is not safe. If it can find no future protocol state where the estimate is different, then the estimate is safe, and the oracle returns true.

Note that this adversary oracle is not an "ideal adversary," in the sense that it's attack may succeed where it would fail in the real world. This is a result of the adversary oracle being a lower-bound due to efficiency reasons.

Note that this oracle is a lower-bound in one direction: it will never say an estimate is safe when it is not safe, but it may say an estimate is not safe when it is safe. This technique of making the oracle a lower-bound is used in all current safety oracles, as it generally makes reasoning about the oracle easier and running them more efficient.

### [Clique Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/clique_oracle.py)
At a high level, the Clique Oracle can be thought of as looking at a given view and deciding if it is worth attacking with the above adversary in the first place.

First, from the protocol state and given estimate, we construct a graph in the following way:
1. Create a node for each validator in the graph.
2. For each pair of validators, if each validators has a latest message the other with the given estimate and cannot see a message from each other in the future that is not on the given estimate, create an edge between them.

The name of this oracle gives a good clue as to the next step: we search for the biggest clique of validators in the graph. If this clique is greater than 50% by weight, then we can say that we have some degree of fault tolerance on this estimate. Otherwise, the majority of validators are not locked into this estimate, and we cannot say this estimate is safe.

The intuition for this oracle is fairly straight forward: as the estimator functions are determined by validator weight, if the majority of validator weight is locked into seeing a single estimate, this estimate is safe.

Note that this oracle is also a lower bound and only recognizes safety in certain situations.

### [Turan Oracle](https://github.com/ethereum/cbc-casper/blob/master/casper/safety_oracles/turan_oracle.py)
This oracle uses a very similar process to the Clique oracle, in that it considers edges between validators in graph. However, instead of performing a search for the largest clique in this graph (or even constructing the graph), the oracle uses [Turan's Theorem](https://en.wikipedia.org/wiki/Tur%C3%A1n%27s_theorem) to find the minimum size of a clique that must exist in this graph.

From there, it uses the same process as above to detect if the estimate is safe as well as calculate the (minimum amount of) safety that must exists on this estimate.

------

There are many other designs for oracles that may/will exist in the future that should be explored, exploring different points of the efficiency/lower-bound tradeoff curve.

Some criteria must be preserved across safety oracles; for example, if a safety oracle can recognizing an estimate is safe in some view, it should clearly be able to recognize these estimates are safe in future views.

If you're interested in thinking about safety oracles (and maybe designing/implementing some), you can join the conversation [here](https://github.com/ethereum/cbc-casper/issues/134).

## Isn't it easy to recognize some trivial cases where an estimate is safety? For example, if all of the validators have the same estimate, can we safely decide on that estimate?
Surprisingly, no. It's worth talking about this because it's actually fairly unintuitive.

To detect safety, we need to be able to say more than just "validators latest messages have the same estimate," as there may be as-of-yet-undelivered messages floating around the network. This is a result of wanting to be able to have a consensus protocol that is safe with no timing assumptions!

Reasoning about the possible existence of these messages (and figuring out if there's any possibility they will change the validators' estimates) is exactly what the oracles described above do.

They do this by taking advantage of an as-of-yet-unmentioned part of every CBC Casper consensus protocol. That is, whenever a validator makes a message, they include with it a commitment to the other messages they've seen from other validators. This is called a "justification." With this, it becomes possible for us to reason about what undelivered messages might be floating around the network.

## Safety with no timing assumptions...is there a name for that?

A consensus protocol that is safe with no timing assumptions is called an asynchronously safe consensus protocol. Asynchronous means we make no assumptions about how long it takes messages to deliver, while a synchrony assumption means we assume there is a maximum time it will take a message to be delivered.

All protocols derived using the CBC approach are asynchronously safe consensus protocols.

## What is liveness?

All CBC Casper consensus protocols are derived to satisfy the above consensus safety proof, and thus different protocol-following nodes will not make conflicting decisions in some context.

However, having a safe consensus protocol isn't enough for our protocol to be useful. For example, we can trivially create a safe consensus protocol by saying "no nodes are allowed to make decisions ever." It's clearly impossible for them to make conflicting decisions in this case.

We must further show that CBC Casper consensus protocols will be useful, in the sense that they will actually produce decisions on values. We'll simplify a bit and call this liveness.

// TODO: talk about plausible liveness??? can't get stuck???

There's still [some work to do]() as far as specifying/measures/proofs of liveness.

## How does Casper TFG relate to other Proof of Stake protocols that exist today?

For the purpose of this comparison, we will split all existing PoS consensus protocols into two groups: those with deposits and slashing and asynchronous safety, and everything else.

All Casper protocols (FFG, TFG) satisfy this condition, as well as other protocols such as Tendermint. Many other protocols (such as early-day PoS algorithms and current DPoS protocols) do not satisfy these conditions.

The arguments for deposits and slashing conditions are fairly straight forward: without these, we have to make significantly more assumptions about the coin-holders/validators for the protocols we make to be safe. As a side note, if you're unsure what slashing conditions are, see [here](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ#that-shows-how-chain-based-algorithms-solve-nothing-at-stake-now-how-do-bft-style-proof-of-stake-algorithms-work).

Furthermore, having access to validator deposits give us significantly more control over the participants in the protocol...

The argument for asynchronous safety also follows the same logic: it's a much weaker assumption to make than "all messages will be delivered within some bound," and as such is better suited to the extremly adversarial public blockchain world. Making a timing assumption that's shorter than the order of, say, weeks, can be a danger for public blockchains.

Within the category of the protocols that have deposits, slashing, and asynchronous safety, further differences can be noted, of course. For a treatment of the subject, check out this [Tendermint blog post](https://blog.cosmos.network/consensus-compare-casper-vs-tendermint-6df154ad56ae).

## What is the tradeoff triangle?

Another way of classifying different fault tolerance consensus protocols is through the context of a "tradeoff triangle."

![Fault Tolerance Consensus Protocol Tradeoff Triangle](https://raw.githubusercontent.com/wiki/ethereum/cbc-casper/graphics/Tradeoff-Triangle.jpg)

Essentially, all fault tolerance consensus protocols are forced to make tradeoffs, between the number of nodes that come to consensus, the communication overhead of the consensus protocol (on a per block or decision or second basis), and how long it takes for finality to be reached. To understand the triangle more fully, we can explore some consensus protocols on where they exist in within the triangle.

Consensus protocols that only create finalized blocks have low latency and parameterizations in the purple area in the picture below.

![Always Finalized](https://raw.githubusercontent.com/wiki/ethereum/cbc-casper/graphics/Always-Final.jpg)

Note that their their overheads for any different node counts may vary. Some examples of these protocols include [Tendermint](https://tendermint.com/static/docs/tendermint.pdf), [Honey Badger](https://eprint.iacr.org/2016/199), [Dfinity](https://dfinity.org/pdf-viewer/pdfs/viewer?file=../library/dfinity-consensus.pdf), and [PBFT](http://pmg.csail.mit.edu/papers/osdi99.pdf).

Traditional blockchain protocols, on the other hand, have no finality, but can have an arbitrarily high number of consensus-forming nodes with the same incredibly low protocol overhead. They exist in the purple dot on the below graphic (because they lack finality):

![No Final](https://raw.githubusercontent.com/wiki/ethereum/cbc-casper/graphics/No-Final.jpg)

Examples of these protocols include Nakamoto Consensus, PPC, NXT, Snow White, Ouroboros and many other PoS protocols.

The question remains: where does CBC Casper exist in this triangle? It can't avoid making the tradeoff (no one can), but, perhaps it can exist with a parametrization in the middle of the tradeoff triangle with a reasonably low latency to finality, reasonably large number of validators, and reasonably low overhead.

Notably, in the case of maximally low overhead for any number of validators, the latency to finality is finite (though unbounded), unlike in Nakamoto consensus or most proof-of-stake protocols, which have no finality (or, if you like, infinite latency to finality).

To talk about Casper FFG, we should be clear about whether the overhead's basis is per underlying PoW block (in which case its parameterizations can explore the tradeoff fully), or per decision (in which case it's like PBFT and is stuck to one side of the triangle).

If you want more reading about the tradeoff triangle, see a great post from Vitalik on the issue [here](https://medium.com/@VitalikButerin/parametrizing-casper-the-decentralization-finality-time-overhead-tradeoff-3f2011672735), or Vlad's original twitter thread [here](https://twitter.com/VladZamfir/status/942271978798534657).


## What is an "in-protocol" fault tolerance threshold?

Traditional consensus protocols explicitly tolerate up to `f` faults, where `f` is some number of the `n` nodes that are coming to consensus. That is, if more than `f` nodes are faulty in some way, then the consensus protocols may cease to give any guarantees to nodes coming to decisions, and two nodes may decide on different outputs.

The safety proof of these protocols relies on each node tolerating at most  `f` nodes failing. This is a in-protocol fault tolerance threshold, as the all nodes must have the same value for `f`.

You may hear this referred to by "____ can tolerate up to 1/3 of validators, by weight, being faulty." This assumption of at most 1/3 of validators being faulty is an in-protocol fault tolerance threshold.

CBC Casper is unique as it does not need an in-protocol fault tolerance threshold. That is, different nodes can decide different values for the amount of faults that they are willing to tolerate. TODO: reword.

We will explore the benefits of an out-of-protocol fault tolerance threshold in a later question.


## Why is 1/3 used as the in-protocol fault tolerance threshold?
Many protocols use 1/3 as the maximum number of faults they can tolerate, and it's reasonable to wonder why this is the value. Essentially, this number walks the line between tolerating safety and liveness faults.

For safety reasons, we don't want validators that are following the protocol to make different decisions. For liveness, want them to be able to make a decision.

Now, let's say we have `n` total nodes who are trying to reach consensus, of which there are `f` byzantine nodes. Finally, we say that at least `t` nodes must "agree" for there to be a decision.

First, let us consider safety. Let's say that the `n - f` nodes are split into two equally sized groups of `(n - f) / 2`. Because the `f` nodes may act arbitrarily and tell each equal sized group different things, we want to make sure that `(n - f) / 2 + f` nodes isn't enough to make a decision. If it is, the two equal sized groups could decide different things, and we would have a safety failure. Thus, we know `t > (n - f) / 2 + f`.

Now, let us consider liveness. We want to make sure that the `n - f` nodes can come to consensus, else the faulty `f` nodes going offline could stop the rest of the nodes from coming to consensus. Thus, we know `n - f >= t`.

We can combine the constraint `n - f >= t` and `t > (n - f) / 2 + f`, to that get `n - f > (n - f) / 2 + f`. With some basic algebra, we know `n/3 > f`. Thus, this is why 1/3 is used as the traditional fault tolerance threshold in many protocols.

## Why can't other consensus protocols remove their in-protocol fault tolerance threshold?

We'll be brief here, but most consensus protocols we're discussing here (PBFT, Tendermint, Casper FFG) have a build in concept of "rounds" or "epochs." As such, they need the property that if some of the validators advance to the next round, all the validators need to advance with them, else the protocol can get stuck.

The argument can be generalized to: nodes with the same set of consensus-relevant messages must have the same "estimate" on what they think consensus is, otherwise they may get stuck. So far, all proposed round-based protocols do not have this property.

Because CBC Casper has no concepts of rounds, all derived CBC protocols have the property that no matter a nodes fault tolerance threshold, they will have the same estimate as nodes with the same set of consensus-relevant messages (assuming less than the number of faults in the common future of these nodes).

As such, it is possible for CBC Casper to remove the fault tolerance threshold from the protocol entirely; nodes can choose the amount of other nodes that they will tolerate equivocating.

## What is the benefit of no in-protocol fault tolerance threshold?
Here, we will briefly venture into "mechanism design for Casper protocols", specifically in the context of PoS protocols for public blockchains.

Essentially, have an in-protocol defined fault tolerance threshold gives cartels an incentive to form around these points. For example, consider that if 2/3 of validators can finalize blocks with no input for the other validators, this creates two focal points for cartels to form: 1/3 + _e_, and 2/3 + _e_.

The smaller cartel can stop any blocks from being finalized, and the larger cartel can finalize blocks without any input from the other validators (not at the same time, of course). In the case of public blockchains, as cartelization and centralization concerns should be the forefront of our minds, this is clearly a dangerous concern. As such, being able to remove the fault tolerance threshold from the protocols is beneficial as makes it harder for cartels to form and perform the above attacks.

You can read more about the goals of making Casper cartel resistant in this History of Casper posts, 1(https://blog.ethereum.org/2016/12/06/history-casper-chapter-1/), [2](https://blog.ethereum.org/2016/12/07/history-casper-chapter-2/), [3](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-3-70fefb1182fc), [4](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-4-3855638b5f0e), and [5](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-5-8652959cef58)


## Is CBC Casper efficient?
When talking about efficiency (specifically for Casper TFG), there are two major efficiency considerations: validator overhead and network overhead.

For validator overhead, there are two important considerations: the forkchoice, and safety detection. In both cases, there are some clever optimizations we can make to minimize the amount of work validators have to do.

The optimizations to the forkchoice are fairly straight forward. As the forkchoice follows the Greedy Heaviest Observed Subtree Rule, you can imagine we can take some graph G that represents the blocks and reduce it to some graph G', where G' is a graph with the minimal number of nodes that are needed for the forkchoice to run and return the same output.

For example, let's imagine we have blocks A, B, and C, where A <- B <- C (A is the parent of B, B is parent of C, A is the genesis). In this case, it's clear that determining the forkhoice is pretty easy: the intermediate node B isn't really needed - and so we could remove it in the reduced graph that the forkchoice runs on.

The safety oracle optimizations are described in the questions about safety oracles above. In general, safety oracles can be make more efficient by making them a lower bound as well as cacheing.

If you're interesting in specifying and/or implementing on either of the above optimizations, please [reach out](https://gitter.im/cbc-casper/Lobby)!

For network overhead, see the above section discussing the tradeoff triangle. TL;DR: Casper TFG has the ability to tradeoff time to finality, number of validators, and network overhead in any direction it wishes!

# How does the CBC approach relate to sharding?

Sharding is a proposed method for scaling blockchains. You can read another great FAQ about it [here](https://github.com/ethereum/wiki/wiki/Sharding-FAQ). Sharding fits nicely into the CBC approach, as one of the data structures we can replicate is a sharded blockchain!

You can see the start of some research [here](https://twitter.com/VladZamfir/status/945358660187893761). There's also a good talk on CBC Casper sharding, linked in the resource list below.


## What other resources can I used to learn about CBC Casper?

Check out the [resource list!](Resource-List.md) It contains all the resources for understanding CBC Casper that you could ever want :D
