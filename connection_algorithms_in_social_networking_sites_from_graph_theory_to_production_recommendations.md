# Connection Algorithms in Social Networking Sites: From Graph Theory to Production Recommendations

## Model the social graph

Every connection algorithm on a social platform starts with the same abstraction: a graph. Users are vertices (or nodes), and relationships—friendships, follows, subscriptions, blocks—are edges. The direction of an edge depends on the semantics of the relationship. A friendship on a symmetric platform is typically modeled as an undirected edge: if Alice is friends with Bob, Bob is friends with Alice. A follow on a microblogging platform is directed: Alice can follow Bob without reciprocation, so the edge points from follower to followee. Mixed platforms often maintain both: an undirected “friend” layer for mutual access control and a directed “follow” layer for content distribution.

Not all edges carry equal weight or originate from the same intent. Explicit edges are created through deliberate user actions: sending a friend request, accepting it, subscribing to a channel, or adding a close-friends list entry. Implicit edges are inferred from behavior: @mentions, photo tags, co-attendance at events, shared group membership, or repeated replies. Explicit edges define trust boundaries and privacy policies; implicit edges are stronger signals for recommendation ranking because they reveal latent affinity even when no formal relationship exists. Most production systems maintain separate edge types or a typed edge property rather than collapsing them into a single binary adjacency.

At social-network scale—hundreds of millions of users and billions of edges—the graph is extremely sparse. An adjacency matrix with one row and column per user would require O(n²) storage and be mostly zeros, making it impractical for online traversal. Adjacency lists store only existing edges, typically as compressed sparse row (CSR) structures or per-node edge shards in a distributed key-value store. For billion-edge graphs, adjacency lists combined with sharding by node ID are the default; matrices are reserved for small, dense subgraphs or offline spectral computations where the full spectrum is needed.

To go beyond topology, production systems use property graphs. Nodes carry attributes such as profile details, interests, geolocation, and account age. Edges carry weights, labels, and timestamps: weight might encode interaction frequency, while the timestamp records when the connection was created or last refreshed. This lets algorithms filter by recency, weight paths by relationship strength, and join graph traversals with user-attribute filters in a single query.

Finally, the graph is never static. Edges form when users connect, strengthen through repeated interaction, and dissolve through unfollows, blocks, or account deactivation. Treating the social graph as time-varying means storing edge lifecycles, not just current state, and designing algorithms—random walks, Personalized PageRank, graph neural networks—to consume temporal snapshots or continuous streams of edge updates rather than a single frozen adjacency.

## Friend-of-a-friend and triadic closure scoring

Connection recommendations in social graphs usually start from a simple observation: two strangers who already occupy overlapping neighborhoods are more likely to form a tie than two randomly selected users. In production systems, this intuition is operationalized as a link-scoring layer that generates candidate edges before a heavier ranking model re-orders them.

The baseline signal is common-neighbor counting. For a source user u and a candidate user v, compute the size of the intersection between their friend sets: \|N(u) ∩ N(v)\|. Each shared friend represents a friend-of-a-friend path of length two. A raw count works as an initial filter, but it is noisy: a power user with thousands of connections will share neighbors with almost everyone, inflating scores indiscriminately.

This observation motivates triadic closure. Users who share a mutual friend are statistically more likely to connect than users who do not, a phenomenon captured by graph clustering and closure triads. Rather than treating every shared neighbor equally, systems can weight each common neighbor by the strength of the two edges that form the triangle—u to the mutual friend, and that friend to v. If both edges are strong, the candidate edge inherits higher confidence.

Raw counts still ignore interaction quality. Edges should be weighted by interaction recency and frequency—likes, comments, replies, and direct messages. A mutual friend with whom the user exchanged messages yesterday contributes more than one with whom they last interacted two years ago. Decay functions, such as exponential time decay on timestamped events, keep the signal responsive to current behavior while preserving historical context.

High-degree nodes distort these signals unless the score is normalized by node degree. Dividing the raw or weighted common-neighbor count by a function of \|N(u)\| and \|N(v)\|—for example, Adamic-Adar or Jaccard-style normalization—penalizes candidates connected through hubs and raises the relative visibility of users linked through tight, niche circles. This prevents power users from dominating the candidate pool simply because they appear in everyone's friend-of-a-friend list.

Finally, the system fuses multiple signals into a ranked candidate list for downstream ranking. A typical pipeline blends normalized common-neighbor scores, triadic-closure weights, interaction-recency features, and possibly graph embeddings into a feature vector. Each candidate is scored, sorted, and truncated to a manageable shortlist—often hundreds or thousands of users per request—before a learning-to-rank model applies final production ranking.

This layer is intentionally lightweight. It runs on precomputed graph traversals or materialized neighbor tables, keeping latency low while delivering high-recall candidates to the next stage.

## Production "People You May Know" algorithms

Production “People You May Know” (PYMK) systems rank connection recommendations across four stages: retrieval, feature assembly, scoring, and post-processing. Retrieval narrows the member corpus to a manageable candidate set; feature assembly joins graph, profile, and behavioral signals; scoring applies a learned ranker; post-processing applies diversity, freshness, and safety filters. Within the 45-day window ending 2026-11-03, the provided evidence set contains no public disclosures from Meta, LinkedIn, TikTok, or X describing PYMK ranking features, model architectures, or experiment results. Therefore, any statement attributing a specific feature list, embedding dimension, or launch percentage to a named platform is unverified and must be supported by a primary source [Citation needed: Meta engineering disclosure, 2026-XX-XX] [Citation needed: LinkedIn engineering blog, 2026-XX-XX] [Citation needed: TikTok engineering blog, 2026-XX-XX] [Citation needed: X engineering blog, 2026-XX-XX].

Two algorithmic families dominate candidate scoring. Collaborative filtering treats connection formation as implicit feedback. User-user similarity computes proximity between two members through shared contacts, group co-membership, employer overlap, or content co-consumption. Item-item similarity scores a candidate by its resemblance to members already in the viewer’s network, formalizing the “friends of friends” intuition. These models are interpretable and easy to backtest, but they suffer under sparsity and provide thin coverage for new or low-activity accounts. Graph-embedding approaches such as node2vec and GraphSAGE learn continuous vector representations for every member. node2vec uses biased random walks governed by return and in-out parameters to balance homophily against structural equivalence; GraphSAGE aggregates sampled neighbor features through mean, pooling, or LSTM aggregators, which adapts better to dynamic graphs and attribute-rich nodes. Production systems frequently hybridize both: embeddings generate coarse candidate sets, while collaborative features refine precision in the final top-k stage [Citation needed: graph-embedding recommendation paper or platform disclosure, 2026-XX-XX].

Offline batch precomputation and online real-time feature injection operate as separate layers with different latency and freshness trade-offs. Batch pipelines run on fixed schedules—typically hourly or nightly—over full graph snapshots. They materialize embedding tables, precompute mutual-friend counts, Jaccard similarities, and store ranked candidate lists in key-value stores for edge serving. This yields predictable p99 latency but introduces feature staleness measured in hours or days. Online injection augments precomputed scores at request time with real-time signals: recent session activity, location check-ins, acceptance-decline feedback from the last N minutes, trust-and-safety flags, and inventory constraints. A lightweight online ranker—commonly a gradient-boosted tree or shallow neural network—re-ranks candidates before serialization to the client, mitigating offline/online skew but increasing per-request compute [Citation needed: batch-vs-online recommendation architecture, 2026-XX-XX].

Experiment programs measure growth and safety concurrently. Primary acceptance metrics include connection acceptance rate—the fraction of displayed recommendations that result in an accepted invitation—and downstream retention, measured by whether accepted connections generate messaging, content interaction, or repeat sessions within a defined cohort window. Trust guardrails track spam report rates, block rates, and account-flag rates following a recommendation. Teams generally accept an acceptance-rate lift only if report and block rates remain within predefined thresholds, preventing engagement optimization from degrading overall network quality [Citation needed: PYMK experimentation and metrics disclosure, 2026-XX-XX].

Because the provided evidence set is empty, every platform-specific claim—exact feature names, model dimensions, experiment dates, launch percentages, or metric thresholds—requires citation and verification from engineering blogs or peer-reviewed papers published within recency_days=45 [Citation needed: placeholder for platform-specific PYMK paper, 2026-XX-XX].

## Graph embeddings and ML-based link prediction

Random-walk embedding methods such as DeepWalk and node2vec treat a social graph as a corpus of sequences. DeepWalk runs truncated random walks from each node, then applies the Skip-gram objective from NLP to maximize the probability of co-occurring nodes within a fixed context window. The result is a low-dimensional vector per user where proximity in embedding space reflects proximity in the graph. node2vec extends this with biased random walks controlled by return (p) and in-out (q) hyperparameters, letting engineers trade off breadth-first against depth-first exploration. When p and q favor BFS-like walks, users who play similar roles—two community moderators in different regions, for example—appear close in vector space even if they have never interacted. That closeness captures structural equivalence: nodes with similar neighborhoods occupy similar regions of latent space, which is directly useful for suggesting “people like you” connections.

These methods are unsupervised. They learn representations purely from observed topology, producing a static lookup table that must be retrained as the graph evolves. Supervised GNN link prediction takes a different approach. Models such as GraphSAGE, PinSage, and Relational GCNs train directly on observed edges and side features. GraphSAGE samples a fixed number of neighbors at each layer and aggregates their feature vectors—mean, pooling, or LSTM aggregation—to build a user embedding that can be scored with a dot-product decoder. PinSage, designed for Pinterest-scale bipartite graphs, fuses random walks with graph convolutions and uses distributed sampling to traverse billions of edges without materializing the full adjacency matrix. Relational GCNs extend message passing to heterogeneous graphs where edges carry types—follow, mention, block—allowing the model to weight each relation differently during aggregation. The practical distinction is inductive versus transductive learning: GNNs generalize to unseen nodes and incorporate profile attributes or timestamps, whereas random-walk embeddings do not naturally handle nodes absent from training.

Negative sampling converts link prediction into binary classification. For each positive edge (u, v), the model draws k non-edges—pairs with no recorded connection—as negative examples. Teams commonly sample negatives uniformly from the user catalog or in proportion to node degree, because high-degree nodes generate more plausible hard negatives. More advanced pipelines use hard-negative mining, selecting candidate pairs that are currently close in embedding space but unconnected, which sharpens decision boundaries at the cost of longer training times. The loss pushes positive pairs together while pushing sampled negatives apart, calibrating the embedding space for ranking rather than pure reconstruction.

Serving at scale rules out exhaustive pairwise scoring. Instead, platforms index user vectors in an approximate nearest-neighbor (ANN) system—typically HNSW, IVF, or ScaNN—and retrieve the top-K nearest candidates for a given user in milliseconds. A secondary re-ranker can then apply business logic, such as suppressing blocked users or boosting mutual connections, before the final recommendation reaches the feed. Because ANN returns approximate results, recall targets are usually monitored alongside latency; dropping recall below product thresholds often triggers re-indexing or index-parameter tuning.

Cold-start users break topology-only methods. A new account with zero edges has no random-walk context and no neighbor messages to aggregate. A practical fallback is to initialize embeddings from side features—signup source, imported contacts, profile interests—through a small MLP, then refine them as edges appear. GraphSAGE-style neighbor aggregation is particularly useful once the first connections exist: it can compute a usable embedding for a brand-new user from immediate neighbor features without retraining the full table. Until enough signal accumulates, most products blend popularity-based suggestions with feature similarity rather than relying on graph structure alone.

Specific benchmark figures or deployment case studies were not found in provided sources.

## Community detection and clustering

Social graphs are dense and heterogeneous: a single user may belong to a university alumni circle, a professional guild, and several hobbyist groups simultaneously. Identifying these circles at scale requires converting raw adjacency into actionable community structure.

**Louvain and Label Propagation.** Louvain is a greedy, hierarchical modularity optimization algorithm. It repeatedly moves nodes between communities to maximize modularity, then aggregates communities into super-nodes and repeats. The result is a hard partition—a dendrogram of nested, non-overlapping communities—computed in near-linear time on many real-world graphs. Label Propagation takes a different tack: each node initializes with a unique label and iteratively adopts the most frequent label among its neighbors. Ties are broken randomly, making the method fast and easily parallelizable, though the final partition can depend on initialization and iteration order. Both algorithms optimize modularity, which measures the density of edges inside communities relative to a null model.

**Hard partitions versus overlapping communities.** Hard partitions assign every user to exactly one community. That simplification works for broad segmentation, but social identities are rarely exclusive. Overlapping community models such as BigClam represent community membership as a set of latent affiliation factors; a user can belong to several communities with different strengths, reflecting the reality that a developer might participate in both a language-specific group and a regional tech meetup. Overlapping models capture multi-faceted identity at the cost of more complex inference and less straightforward operationalization than a simple community ID column.

**From membership to product.** Community membership is a direct input to ranking and recommendation surfaces. Feed ranking can boost content authored by members of the same community, increasing relevance without relying solely on explicit follows. Group recommendation engines can surface communities whose existing members structurally resemble the viewer, and connection suggestions can prioritize users who share multiple communities or who act as bridges between otherwise sparse clusters. Bridging nodes are especially valuable because they introduce novel information while remaining socially proximate.

**Incremental detection for dynamic graphs.** Recomputing communities from scratch on every edge addition or deletion is impractical for graphs that evolve continuously. Incremental approaches localize the recomputation: when an edge changes, only communities containing the affected endpoints are candidate sites for update. Streaming variants of Label Propagation and local modularity adjustments allow systems to maintain a stable community assignment with bounded work per graph update, trading occasional staleness for throughput.

**Complexity at social-network scale.** At billions of edges and millions of communities, even near-linear algorithms face storage, partitioning, and synchronization challenges. Louvain and Label Propagation are typically implemented on distributed graph engines using vertex-cut or edge-cut partitioning, with approximation and sampling used to bound latency. Memory overhead for community metadata and the cost of cross-partition communication often dominate runtime, so production systems combine offline hierarchical clustering with online, community-aware retrieval rather than recomputing global partitions in real time.

## Centrality, influence, and shortest paths

Social graphs turn “who knows whom” into measurable signals. For backend and ML teams building connection products, the first step is translating raw edges into scores that answer who matters, how far apart two people are, and which paths actually carry influence.

**Degree, betweenness, closeness, and eigenvector centrality.** Degree centrality is the simplest: count a user’s direct edges. In a social context it captures immediate popularity and local activity, but it says nothing about a user’s position in the wider network. Betweenness centrality measures how often a node lies on the shortest paths between other pairs; high-betweenness users are brokers who bridge otherwise disconnected communities. Closeness centrality is the inverse of a user’s average shortest-path distance to everyone else, reflecting how quickly that user can reach or influence the network. Eigenvector centrality goes one step further: a user is important if they are connected to other important users, so it captures prestige and echo-chamber effects rather than raw volume.

**PageRank and Personalized PageRank.** PageRank treats links as votes and models a random surfer who follows edges with a damping factor and occasionally teleports. In social networks it ranks users by the quantity and quality of endorsements pointing at them, making it useful for global influencer lists. Personalized PageRank modifies the teleport distribution to restart at a specific user or small seed set. The result is a user-specific relevance score: instead of “who is influential overall,” it answers “who is influential to me,” which maps naturally to suggested follows and ranked discovery feeds.

**BFS and Dijkstra for degrees of separation.** Breadth-first search explores unweighted graphs layer by layer and is the standard tool for computing friend-of-friend depth and degrees of separation. When edges carry weights—such as message frequency, recency, or affinity—Dijkstra’s algorithm finds the lowest-cost path and supports connection-path features like relationship strength along a chain. These distances feed ranking models, contact suggestions, and privacy boundary checks.

**Approximation at scale.** Exact betweenness centrality is prohibitive on billion-edge graphs, so production systems use sample-based betweenness, running the algorithm from a random subset of source nodes and scaling the results. For distances, landmark-based methods precompute shortest-path distances from a small set of landmark nodes and estimate any pair’s distance via the triangle inequality, trading bounded error for constant-time lookups.

**From scores to product.** Centrality outputs become features downstream: PageRank and eigenvector scores surface macro-influencers; betweenness identifies niche bridge accounts for community seeding; closeness and personalized PageRank rank suggested follows; and BFS/Dijkstra path lengths power viral-path features, cascade prediction, and “you are X degrees away” messaging. The engineering challenge is usually not choosing one algorithm, but combining global centrality with user-specific personalization while keeping latency and index costs under control.

## Scalability, storage, and real-time constraints

Running connection algorithms at social-network scale means balancing graph expressiveness against throughput, staleness, and infrastructure cost. Graph databases such as Neo4j and Amazon Neptune are optimized for transactional, neighborhood-scoped traversals—finding second-degree connections or mutual friends for a single user. Distributed graph-processing systems in the Pregel lineage, including Giraph and Spark GraphX, are built for batch, whole-graph analytics such as computing PageRank or connected components across billions of edges. The former typically serve online recommendation APIs; the latter usually run offline to materialize candidate sets. Choosing between them is less about raw speed and about whether your workload is read-heavy traversal (graph database) or vertex-centric parallel computation (distributed processor).

Precomputed friendship graphs shift cost from query time to write time. When a follow edge is created, a background job updates candidate lists for “people you may know,” so feed and search can serve suggestions by simple key lookup. This works well for shallow recommendation surfaces but suffers staleness: a new mutual connection may not appear until the next batch job runs. On-the-fly traversal guarantees fresh results at query time, but exploring even two hops across a user with tens of thousands of followers can touch millions of edges. Production feeds usually adopt a hybrid: precomputed top-K candidates for the initial retrieval stage, followed by on-the-fly filtering or re-ranking using real-time graph signals.

Sharding determines whether that traversal stays local or becomes a cross-network chatter problem. Sharding by user ID keeps a user’s edges on a small set of nodes, which favors edge-cut partitioning: edges are divided among machines while endpoint vertices may be replicated. Edge-cut is intuitive and works when vertex degrees are moderate, but high-degree vertices (celebrities, bots) become hot spots and generate heavy inter-node traffic during traversal. Vertex-cut partitioning, used in systems such as GraphX and PowerGraph-inspired engines, splits high-degree vertices across machines and assigns edges to the machine that owns the vertex fragment. This balances load for skewed graphs but complicates transactional consistency and makes single-hop lookups more expensive because a logical vertex may live in multiple places.

Latency budgets for connection suggestions inside a recommendation feed must fit inside the overall page load. If the feed must render in 100–200 milliseconds, the candidate-generation stage—including graph lookup—typically has a budget of roughly 10–30 milliseconds. That leaves time for scoring, personalization, and ad insertion. Deeper traversal or remote shard queries can blow this budget, which is why many systems cap connection-suggestion queries at depth two and enforce per-shard timeouts. Specific latency numbers for a given stack are not found in provided sources.

Finally, friendship and follow state replicated across regions forces a CAP tradeoff. Strict linearizability ensures that a follow is visible everywhere immediately, but it requires cross-region coordination and can reduce availability during partitions. Most social networks choose eventual consistency: writes are accepted locally and propagated asynchronously, so users can follow and post even if a region is isolated, at the cost of temporary inconsistencies such as a follower count that lags or a follow action that briefly disappears. Conflict resolution strategies—last-writer-wins, vector clocks, or CRDTs—must be chosen based on whether losing a rare follow edge is acceptable or whether the system must converge to a deterministic merged state.

## Ethics, privacy, and transparency

Connection algorithms do more than rank candidates; they shape the graph itself. By repeatedly surfacing people who resemble existing contacts, these systems can amplify homophily—the tendency for individuals to associate with others who share political views, geography, language, or identity. In production, a “people you may know” model trained on historical edges can harden segregation even when no protected attribute is explicitly used. Proximity signals, mutual-friend counts, and shared group memberships act as proxies that reinforce existing social silos, reducing serendipity and limiting exposure to differing viewpoints. Teams should measure assortativity by demographic and behavioral cohorts, not just overall precision or recall, to detect whether the recommendation surface is unintentionally fragmenting the network.

Explainability is the next design requirement. A user receiving a connection suggestion should understand why that person appeared. Surface-level explanations such as “You both work at Acme” or “You have 12 mutual connections” are preferable to opaque model scores. Where model internals are complex, provide counterfactual-style reasons (“If you had not imported contacts from your email address book, this suggestion would not appear”) and expose feature contributions in account settings. Explainability also supports debugging: when engineers can trace a suggestion to contact-import, location clustering, or lookalike modeling, they can identify which signal introduced unwanted bias.

Data minimization and consent must govern the signals fed into connection models. Contact-import flows should request explicit permission before harvesting address-book entries, and imported contacts should be stored only as long as necessary to generate suggestions. Location-based suggestions require granular, revocable location consent rather than blanket “improve my experience” toggles. Lookalike suggestions—users who resemble a person’s existing network—should not rely on sensitive attributes unless a clear lawful basis and user opt-in exist. Preference signals should be purpose-limited: data collected for connection recommendations should not be repurposed for advertising or content ranking without additional consent.

The regulatory context as of late 2026 includes GDPR, CCPA/CPRA, and emerging AI governance frameworks, but specific post-2025 developments are not found in the provided sources. Generally, GDPR requires a lawful basis for processing personal data and offers rights to explanation and erasure; CCPA/CPRA grants Californians opt-out rights for sales and sharing of personal information. Emerging AI governance may impose additional transparency and risk-assessment obligations on recommendation systems. Product and engineering teams should treat these regulations as design constraints, not afterthoughts.

Finally, implement standing audit checkpoints. Run bias testing before model deployment and on a recurring schedule, comparing suggestion distributions across protected and behavioral groups. Offer persistent opt-out mechanisms for connection suggestions, contact-import, and location-based ranking. Provide appeal paths so users can dispute incorrect or harmful suggestions, request removal from another user’s recommendation pool, and receive a human-reviewed response within a defined SLA. These checkpoints turn responsible design from a policy statement into an observable production process.

## Developer starter guide and evaluation checklist

Start with a small, instrumentable service before investing in a full graph platform. The following libraries and patterns give you a reproducible baseline for connection recommendations and a path to productionize them safely. This guide assumes you already have user IDs, interaction timestamps, and an adjacency representation available.

### Open-source libraries
- **NetworkX**: pure-Python graph algorithms; best for offline prototyping and common-neighbor computations on graphs that fit in memory.
- **igraph**: faster C-core implementation; useful when NetworkX becomes too slow for medium-sized social graphs.
- **PyTorch Geometric (PyG)** and **DGL**: graph neural networks for learning embeddings from user–user and user–content interactions.
- **Faiss** or **Annoy**: approximate nearest-neighbor (ANN) indexes for retrieving candidate connections from embedding spaces at scale.

### Pseudocode: recency-weighted common neighbors
A simple, interpretable scorer ranks potential connections by shared neighbors, decayed by interaction age:

```
def score_candidate(user, candidate, graph, interactions, lambda_decay):
    shared = graph.neighbors(user) ∩ graph.neighbors(candidate)
    score = 0.0
    for n in shared:
        w = 1.0
        for (a, b, ts) in interactions(user, n):
            w *= exp(-lambda_decay * (now - ts))
        for (a, b, ts) in interactions(candidate, n):
            w *= exp(-lambda_decay * (now - ts))
        score += w
    return score
```

Run this offline nightly to materialize top-K candidates, then filter by business rules (blocks, privacy settings, existing edges).

### Evaluation metrics
Track these before promoting a model to production:
- **precision@k**: fraction of recommended connections that users accept.
- **recall@k**: fraction of actual new connections recovered in the top-K list.
- **AUC-ROC**: ranking quality across all candidate pairs.
- **connection-conversion rate**: percentage of recommended pairs that form an accepted connection within a fixed attribution window.

### Phased rollout
1. **Offline batch scoring**: compute candidate scores in a batch job and store them in a key-value store.
2. **Online feature store**: serve fresh interaction and graph features (degree, mutual count, recency) to the ranking layer.
3. **Real-time ranking layer**: combine offline candidates with online features in a low-latency model or rule-based ranker before serving the feed. Monitor latency and false-positive rates at each stage before advancing to the next.

### Public datasets (verify before use)
Placeholder links to public social-graph datasets require citation verification:
- [Stanford SNAP social networks](https://snap.stanford.edu/data/) (placeholder)
- [NetworkX example graph repositories](https://networkx.org/) (placeholder)

Replace placeholders with reviewed citations and confirm licensing before loading any dataset into a pipeline.

## Diagrams

> **[IMAGE GENERATION FAILED]** Social graph foundation: users as nodes, connections as weighted edges, and a missing edge A–C highlighted through common neighbor B to illustrate friend-of-a-friend and triadic closure.
>
> **Alt:** social graph model nodes edges triadic closure
>
> **Prompt:** Create a clean labeled graph diagram for a technical blog. Draw six circular nodes labeled A through F representing users. Draw solid lines between A-B, B-C, A-D, D-E, and C-F to represent existing connections. Add edge thickness variation or small numeric labels to show interaction strength/weight. Highlight nodes A and C with a dashed line between them to represent a missing potential connection, and mark B as a common friend of A and C with a short annotation 'friend-of-a-friend / triadic closure'. Include a small legend: circle = user, solid line = connection, line thickness = interaction weight, dashed line = predicted missing edge. Use a flat vector style, neutral professional colors (slate, blue, gray), short sans-serif labels, ample whitespace, no photographic elements, no decorative icons.
>
> **Error:** The generated SVG contains an unsupported attribute.

