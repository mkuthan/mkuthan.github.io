---
title: "Awesome notes"
permalink: /awesome/
---

When I found an interesting article or resource, if something opened my eyes I documented it here.

* [Git worktrees](https://dev.to/metal3d/git-worktree-like-a-boss-2j1b) - Trick with bare repository where main/master branch is yet another worktree.

* [Egres: Postgres compatible database for heavy, multi-tenant workloads](https://manishrjain.com/egres) - Aside from Egress, there are many performance-related details regarding MySQL and PostgreSQL.

* [The AI-Native Software Development Lifecycle](https://arxiv.org/pdf/2408.03416) - White paper proposes the emergence of a fully AI-native SDLC, where AI is integrated seamlessly into every phase of development, from planning to deployment.

* [Temporal Logic of Actions](https://pron.github.io/posts/tlaplus_part1) - TLA is a logic for specifying and reasoning about concurrent and reactive systems by Leslie Lamport.

* [How to Write a Git Commit Message](https://chris.beams.io/git-commit) - commit messages matter, how to write them well.

* [Chinchilla](https://arxiv.org/abs/2203.15556) - how to estimate optimal model size and number of tokens for training a transformer language model under a given compute budget.

* [WebAssebly Java runtime](https://github.com/bytecodealliance/endive) - run native code without JNI in a portable way using Endive.

* [SEDA](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2016/Papers/seda.pdf) - staged event-driven architecture.

* [Stop Using Pull Requests](https://a4al6a.substack.com/p/stop-using-pull-requests) - pull requests are an antipattern for private software teams.

* [JVM Anatomy Quarks](https://shipilev.net/jvm/anatomy-quarks/) - mini-post series, where every post is describing some elementary piece of knowledge about JVM internals by Aleksey Shipilëv.

* [Spaced Repetition](https://en.wikipedia.org/wiki/Spaced_repetition) - Learning technique with flashcards to align to forgetting curves.

* [Email Addresses](https://lasans.blog/articles/misc/email-addresses-deep-dive) - Deep dive into email addresses, a lot more than a username and a domain.

* [Java Compact Header Layout](https://www.baeldung.com/java-object-header-reduced-size-save-memory) - Java 25 (JEP 519) to reduce the size of object headers in the Hotspot JVM on 64-bit architectures.

* [Java Evolved](https://javaevolved.github.io/) - A collection of modern Java code snippets. Every old Java pattern next to its clean, modern replacement — side by side.

* [Java Almanac](https://javaalmanac.io/) - Systematic collection of information about the history and the future of Java.

* [The Power of Data Sketches](https://luminousmen.com/post/the-power-of-data-sketches-a-comprehensive-guide) - summary of Theta Sketches, HyperLogLog, Compressed Probabilistic Counting, HyperLogLog Map, Tuple Sketches, Classic Quantiles Sketches, KLL Sketches, REQ Sketches, Frequent Items Sketches and Frequent Distinct Tuples Sketch.

* [GC: From First Principles to Modern Collectors in Java, Go and Python](https://shbhmrzd.github.io/systems/garbage-collection/memory-management/2026/04/01/garbage-collectors-deep-dive.html) - GC recap from McCarthy (1960) and Wilson (1992) papers to Java ZGC. 

* [SQL Differential Privacy](https://www.vldb.org/pvldb/vol11/p526-johnson.pdf) - Add some noise to query result to protect individual privacy.

* [How Google SREs Use Gemini CLI to Solve Real-World Outages](https://cloud.google.com/blog/topics/developers-practitioners/how-google-sres-use-gemini-cli-to-solve-real-world-outages/) - Incident handling at Google.

* [Mean time to mitigation](https://www.oreilly.com/content/generic-mitigations/) - Generic mitigations (rollback, degrade, upsize, block, drain, quarantine) to shorten mean time to mitigation during outage.

* [BigQuery under the hood](https://cloud.google.com/blog/products/bigquery/bigquery-under-the-hood) - Colossus (filesystem), Dremel (query engine), Borg (compute) and Jupiter (network).

* [A Deep Dive into Common Open Formats for Analytical DBMSs](https://www.vldb.org/pvldb/vol16/p3044-liu.pdf) - Parquet, ORC, Arrow, Arrow/Feather.

* [Google Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) - Google system for storing and evaluating ACLs.

* [Fluent Python](https://www.fluentpython.com/) - Companion website for the lizard book.

* [The Zen of Python](https://www.python.org/doc/humor/#the-zen-of-python) - beatiful design rules.

* [Beyond Indexes: How Open Table Formats Optimize Query Performance](https://jack-vanlightly.com/blog/2025/10/8/beyond-indexes-how-open-table-formats-optimize-query-performance) - Compares traditional relational database indexing with open table formats like Iceberg, Delta, and Hudi, explaining why analytical systems rely on data layout rather than B-tree indexes for performance.

* [Smart Home LLM leaderboard](https://github.com/allenporter/home-assistant-datasets/tree/main/reports) - LLM models evaluation for Home Assistant assists, questions and automations.

* [How I Scanned all of GitHub’s “Oops Commits” for Leaked Secrets](https://trufflesecurity.com/blog/guest-post-how-i-scanned-all-of-github-s-oops-commits-for-leaked-secrets) - Github never forgets commits.

* [25 self hosted services](https://hostbor.com/25-must-have-home-server-services/) - Ultimate guide for 25 must have home server services.

* [Vision language models are blind](https://vlmsareblind.github.io/) - VLMs are surprisingly still struggling with low-level vision tasks that are easy to humans.

* [Git configuration](https://blog.gitbutler.com/how-git-core-devs-configure-git/) - How core git developers configure git.

* [BIRD-SQL](https://bird-bench.github.io/) -
BIg Bench for LaRge-scale Database Grounded Text-to-SQL Evaluation, over 12,751 unique question-SQL pairs,
95 big databases. It also covers more than 37 professional domains.

* [Inner Source Patters](https://patterns.innersourcecommons.org/) -
how to use of open source principles and practices for software development within the confines of an organization.

* [Cost optimization of Dataflow pipelines](https://beamsummit.org/slides/2024/CostoptimizationofDataflowpipelines.pdf) - 
beyond optimization, a collection of references to valuable materials.

* [How we built a new powerful JSON data type for ClickHouse](https://clickhouse.com/blog/a-new-powerful-json-data-type-for-clickhouse) - variant and dynamic types, dense storage, arbitrary nesting.

* [Consistency Models](https://jepsen.io/consistency) - consistency models for concurrent systems.

* [Big Data is dead](https://motherduck.com/blog/big-data-is-dead/) - by Jordan Tigani, ex googler, DuckDB advocate.

* [Apache Druid tuning guide](https://imply.io/developer/articles/learn-how-to-achieve-sub-second-responses-with-apache-druid/) - how to achieve sub-second responses.

* [Apache Beam Design Documents](https://s.apache.org/beam-design-docs) - These documents, managed by Googlers, provide an explanation of the Beam programming model and more.

* [Dataflow Streaming Execution Model](https://medium.com/google-cloud/streaming-engine-execution-model-1eb2eef69a8e) -
Processing within exactly-once guarantees and with latencies consistently in the low single-digit seconds.

* [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works) -
How to traverse firewalls, SNAT, CGNAT in mesh networks.

* [Tracking health over debt](https://www.rea-group.com/about-us/news-and-insights/blog/what-good-software-looks-like-at-rea/) -
How to evaluate projects quality using lenses for: development, operations and architecture.

* [How to write efficient Flink SQL](https://www.alibabacloud.com/blog/how-to-write-simple-and-efficient-flink-sql_600148) -
What is a difference between: dual-stream, lookup, interval, temporal and window joins.

* [Part 1](https://engineering.atspotify.com/2023/04/spotifys-shift-to-a-fleet-first-mindset-part-1/),
[part 2](https://engineering.atspotify.com/2023/05/fleet-management-at-spotify-part-2-the-path-to-declarative-infrastructure/) and
[part 3](https://engineering.atspotify.com/2023/05/fleet-management-at-spotify-part-3-fleet-wide-refactoring/) -
Fleet-wide refactoring at Spotify, how to get 70% adoption of shared library in 7 days?

* [Lessons from Building Static Analysis Tools at Google](https://cacm.acm.org/magazines/2018/4/226371-lessons-from-building-static-analysis-tools-at-google/fulltext) -
Finding bugs is easy, but how make them actionable at scale?

* [BigQuery metadata](http://vldb.org/pvldb/vol14/p3083-edara.pdf) -
When Metadata is Big Data.

* [Prompt engineering](https://www.promptopedia.pl) -
How to talk to GenAI (in polish)?

* [Datadog incident](https://www.datadoghq.com/blog/2023-03-08-multiregion-infrastructure-connectivity-issue/) -
Multi-region and multi-cloud architecture didn't necessarily help to avoid the outage if you forget about legacy security in-place update channel.

* [The Engineer/Manager Pendulum](https://www.infoq.com/presentations/hands-on-coding-managers/) -
You don’t have to choose to be one or the other, but that you must choose one at a time.

* [JavaScript event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop)
and [Node.js event loop](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick#what-is-the-event-loop) -
Runtime models for JavaScript in the browser and server side.

* [Learn You a Haskell for Great Good!](http://learnyouahaskell.com/chapters) and [Learning Scalaz](https://eed3si9n.com/learning-scalaz/) -
Side by side comparision.

* [Valhalla](https://openjdk.org/projects/valhalla/design-notes/state-of-valhalla/01-background) -
Mechanical sympathy for Java.

* [test && commit || revert](https://medium.com/@kentbeck_7670/test-commit-revert-870bbd756864) -
How to reduce size of the change to increase velocity? Revert the change always if tests fail!

* [Learning different technologies based in the Scala Programming Language](https://www.scala-exercises.org) -
Coding exercises for Standard library, FP in Scala, Cats and other libraries.

* [Abstract Type Members versus Generic Type Parameters in Scala](https://www.artima.com/weblogs/viewpost.jsp?thread=270195) -
`trait Collection[T] {}` vs. `trait Collection { type T }`.

* [The Principles of the Flix Programming Language](https://flix.dev/principles/) -
Design principles of Flix programming language and Flix compiler. Awesome checklist.

* [Local-first applications with automerge](https://youtu.be/I4aVMYhL8Pk) -
Conflict-Free Replicated Data Type (CRDT), binary protocol, lossless snapshots, JavaScript and Rust (WebAssembly) implementations.

* [Re-architecting Apache Kafka for the cloud](https://youtu.be/ZSuoLgNWBRU) -
Tiered storage, Kraft cluster management (instead of ZK), multi-tenancy (consumer/producer quota, threads, connections, replication quota).

* [Understanding the Python GIL](https://youtu.be/Obt-vMVdM8s) -
Global interpreter lock, the reason why Python doesn't scale on multi-core architectures.

* [Roblox Return to Service 10/28-10/31 2021](https://blog.roblox.com/2022/01/roblox-return-to-service-10-28-10-31-2021/) -
Postmortem from non-trivial 73h outage due to Consul failure, why it took so long?
Consul monitoring didn't work without Consul 😜

* [Exception Handling Considered Harmful](https://www.lighterra.com/papers/exceptionsharmful/) -
If you have always perceived that exception handling doesn't really work.

* [The Scheduler Saga](https://youtu.be/YHRO5WQGh0k) -
Implement Goroutines from scratch: global run-queue, distributed run-queue, work stealing, handoff, cooperative preemption, FIFO vs LIFO.

* [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide) -
Interesting how it differs from JVM, one or two knobs for configuration.

* [Minimal version selection (MVS)](https://research.swtch.com/vgo-mvs) -
Dependency management algorithm to produce high fidelity builds.

* [Documenting architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) -
One or two pagers with the motivations behind important architecture decisions, without ADRs this kind of knowledge evaporates.

* [Code review automated comments](https://github.com/reviewdog/reviewdog) -
Framework used by many tools for commenting code reviews (documentation linters, static code analysis, test coverage).

* [Write a documentation like a pro](https://vale.sh) -
Apply Microsoft or Google [style guide](https://github.com/errata-ai/packages) for your writing.

* [Test sizes](https://testing.googleblog.com/2010/12/test-sizes.html) -
Google way for tests classification: small, medium, large (in addition to test scopes: unit, integration, e2e).

* [Pre-commit: Don’t Git hooked!](https://www.thoughtworks.com/insights/blog/pre-commit-don-t-git-hooked) -
Don't use Git pre-commit hook for checking code quality, valuable checks take too much time to run.

* [Don’t deploy applications with Terraform](https://medium.com/google-cloud/dont-deploy-applications-with-terraform-2f4508a45987) -
Terraform is for static resources management, not for application deployment.
