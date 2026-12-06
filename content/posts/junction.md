+++
date = '2026-12-05T21:35:26+05:30'
draft = false
title = 'Junction'
+++

I got selected for [Junction][100]. I landed in Bengaluru yesterday. I
went straight to Lagrange Point's office in Indiranagar. I'm working on
a digital signal processing unit based on the transport-triggered
architecture. It's to be printed out on a RISC-V tapeout eventually. I
wish to keep parallelism as a top priority to reach good speeds. This is
a live blog that will keep getting updated over time.

# 5 December

I'm currently studying a [research paper][200]. It's a paper that
illustrates design of a TTA-based processor that does FFT for all sizes
from 2^6 to 2^14. Everything in a TTA-based processor is implemented as
a functional unit (FU), including the control unit (CU) that handles the
fetch-decode-execute loop. There is also a loop buffer. It is the
instruction cache, like we have L1i cache in x86 CPUs. Despite all this,
it is possible to support a compiler for generic application
programming. There are address generators and twiddle factor generators,
about which I will learn more later on.

Apart from all that, I think since processors built on TTAs can chain
operations so well, it makes sense to keep Lisp as a front-end language
to program the processor. Apart from that, I think it will naturally
compile down to our desired forms since S-expressions in Lisp also form
a chain.

One of the aims of my project is also formal verificatoin of the
hardware. For that, I'm looking up [Hardcaml][210]. It has natural
support for formal verification unlike SystemVerilog. But, the project
was last updated five years ago. I will look up to see if it's even
usable or not.

Logging off for today. Will continue next day. This blog will be updated
on the night of 6 December.

[100]: https://archive.is/OhCy8

[200]: https://arxiv.org/abs/1905.08239v1
[210]: https://github.com/janestreet/hardcaml
