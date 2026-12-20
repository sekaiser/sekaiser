<img width="1920" height="1080" alt="midnight-systems-guild" src="https://github.com/user-attachments/assets/0d48c21f-8a89-4e2a-ade7-d0efe927ea43" />

# Hey, I'm Sebastian!

I'm a software engineer based in Berlin. I've spent about twenty years building software, much of it in Java. These days I also write a fair amount of Go and Rust.

Some of my favourite engineering problems start with a perfectly ordinary request. Someone wants to see the latest reading from each device in a building. Opening the table takes a minute. By the time I've worked out where the time goes, I'm wondering how much work we can safely skip when the cache falls behind.

I wrote about [that slow table](https://sekaiser.github.io/notes/from-time-series-to-state.html) and [what happens when the cache can't keep up](https://sekaiser.github.io/notes/backpressure-in-a-telemetry-pipeline.html) in my [engineering notebook](https://sekaiser.github.io/).

## Things I've been building

A lot of my work involves software that talks to physical devices. One problem I keep coming back to is what to do when a gateway executes a command and the worker crashes before it can record the reply. Is it safe to try again?

That problem is part of [why I built djob](https://sekaiser.github.io/notes/durable-distributed-jobs.html), a [distributed job engine written in Go](https://github.com/duravela/djob).

Testing these systems has led me down a few other paths.

- [Diorama](https://github.com/pruefwerk/diorama) lets me set up a small world of simulated gateways and devices, inject faults and replay the same scenario without a room full of hardware.
- [spex](https://github.com/pruefwerk/spex) turns acceptance scenarios into Kubernetes tests. I can read through the generated KUTTL steps before I run them.

I also like working on problems I can see. With [Bellotto](https://github.com/pruefwerk/bellotto), I get to draw buildings and furnished apartments in SVG and figure out which bits of furniture should disappear behind a wall.

## Writing things down

I tend to find gaps in my understanding when I try to explain something to someone else. Sometimes all it takes is working through [the first twenty requests sent to a 5% canary](https://sekaiser.github.io/notes/when-five-percent-isnt-one-in-twenty.html) and then adding a second dispatcher.

I write in Emacs with Org mode. Somewhere along the way, publishing those notes became a project of its own. [Berlin](https://github.com/sekaiser/berlin) is the Rust program I use to build [the notebook](https://sekaiser.github.io/).

