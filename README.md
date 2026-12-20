<img width="1920" height="1080" alt="midnight-systems-guild" src="https://github.com/user-attachments/assets/0d48c21f-8a89-4e2a-ade7-d0efe927ea43" />

# Hey, I'm Sebastian!

I'm a software engineer based in Berlin. I've spent about twenty years building and operating software systems, much of that time working in Java. These days I also write Go and Rust.

I like figuring out whether a system does what we wanted it to do. Take a load balancer that sends exactly [5% of requests to a canary](https://sekaiser.github.io/notes/when-five-percent-isnt-one-in-twenty.html). What if every one of those requests is a heartbeat and the canary never sees an alarm?

Sometimes it's my own assumptions that need a closer look. I spent months [experimenting with durable writes](https://sekaiser.github.io/notes/what-it-means-to-own-a-system.html). Cutting the CPU work substantially made surprisingly little difference to throughput.

## Things I've been building

A lot of my work involves software that talks to physical devices. One problem I keep coming back to is what to do when a gateway executes a command and the worker crashes before it can record the reply. Is it safe to try again?

That problem is part of [why I built djob](https://sekaiser.github.io/notes/durable-distributed-jobs.html), a [distributed job engine written in Go](https://github.com/duravela/djob).

Testing these systems has led me down a few other paths.

- [Diorama](https://github.com/pruefwerk/diorama) lets me set up a small world of simulated gateways and devices, inject faults and replay the same scenario without a room full of hardware.
- [spex](https://github.com/pruefwerk/spex) turns acceptance scenarios into Kubernetes tests. I can read through the generated KUTTL steps before I run them.

I also like working on problems I can see. With [Bellotto](https://github.com/pruefwerk/bellotto), I get to draw buildings and furnished apartments in SVG and figure out which bits of furniture should disappear behind a wall.

## Writing things down

I often find gaps in my understanding when I try to explain something. Writing about [a table that took up to a minute to load](https://sekaiser.github.io/notes/from-time-series-to-state.html) led me to a question about [what work we can safely skip when the cache falls behind](https://sekaiser.github.io/notes/backpressure-in-a-telemetry-pipeline.html).

I write in Emacs with Org mode. Somewhere along the way, publishing those notes became a project of its own. [Berlin](https://github.com/sekaiser/berlin) is the Rust program I use to build [the notebook](https://sekaiser.github.io/).
