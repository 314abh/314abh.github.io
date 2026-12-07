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

## 5 December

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

## 6 December

My today's agenda revolves around looking up into FFT (after so long),
recognizing which operations are worth making an instruction out of
(since we must conserve space on the chip), and finally creating few
simple Python scripts to just get an idea of how the processor will
probably behave. Not writing the Verilog straightaway.

I am primarily using old dev blogs and [_Hacker's Delight_][300].
Hacker's Delight (2nd edition), in its chapter seven, has explained
optimizations regarding reversal of bytes. That has been quite helpful.

In TTA-based processor, instructions are kinda like the following:

```
	0 -> r0
	5 -> r1
	0 -> r2
loop:
	r0 -> lsu.ld, r0 -> alu.a
	1 -> alu.add
	alu.r -> r0, lsu.r -> alu.a
	r2 -> alu.add
	alu.r -> r2, r1 -> alu.a
	1 -> alu.sub
	alu.r -> r1, ?!alu.z loop -> gcu.pc
	nop
	r2 -> lsu.d, 100 -> lsu.st
```

Above is the sequence of Assembly instructions to sum up the first five
numbers in the scratchpad memory (please just assume for now there is
one). `r0` stores the addresses, `r1` is the counter and `r2` is the
final sum.

I'm researching more on what are the primitive instructions that a
signal processing unit should have before committing them to the spec
draft. Currently reading the [pschatzmann/fixedpoint-fft][310] and the
[kissfft][320] repos to see which functions can be considered
primitives. I wish to implement only the primitives. That will allow the
ISA to smaller and the chip will also eat less physical material.
Particularly important because my chip is going to be pipelined (not
memory based).

I have created a [repository][330]. It will consist of the specification,
compiler and the hardware Verilog. Logging off for today.

## 7 December

I have finished my research. Today, I will write the specification. I
will also be checking out the [Ibex][400] RISC-V core, compiling it, and
observe how much duration (cycles) it will take for operations that are
going to be performed by our unit. If our unit is not at least twice as
fast, there is no advantage.

Following was the performance of Ibex upon doing some basic FFT
operations:

```
== small rv32imc_zicsr -O2
N16 exact cycles=0x00000BDF mismatches=0x00000000
N16 fast  cycles=0x00000848 mismatches=0x00000000
N64 exact cycles=0x0000456D mismatches=0x00000000
N64 fast  cycles=0x00003052 mismatches=0x00000000
== maxperf rv32imc_zicsr -O2
N16 exact cycles=0x000008EB mismatches=0x00000000
N16 fast  cycles=0x000005DA mismatches=0x00000000
N64 exact cycles=0x0000341B mismatches=0x00000000
N64 fast  cycles=0x00002206 mismatches=0x00000000
```

I estimate that my unit can achieve 16-point FFT in less than half the
cycles reported by Ibex without a huge loss in accuracy. I will be
trying that. Also, for the compiler, I chose Lisp as the front-end. In
Lisp, a normal FFT kernel should look something like this:

```lisp
(defun butterfly ()
  (let (((p q k) (fft))
        (ar (ld p)) (ai (ldi p)) (br (ld q)) (bi (ldi q)) (wr (ld k)) (wi (ldi k))
        ((ur vr) (bf ar br))
        ((ui vi) (bf ai bi)))
    (st p ur)
    (sti p ui)
    (st q (rnd (msu (mul vr wr) vi wi)))
    (sti q (rnd (mac (mul vi wr) vr wi)))))

(set agu.d D)
(set agu.n L)
(set agu.t T)
(set agu.s 0)
(agu-seti 0)
(loop (shl L (sub L (add 1 UL)))   ; L * N/2 / unroll iterations
  (repeat (shl 1 UL) (butterfly)))
```

[100]: https://archive.is/OhCy8

[200]: https://arxiv.org/abs/1905.08239v1
[210]: https://github.com/janestreet/hardcaml

[300]: https://en.wikipedia.org/w/index.php?title=Hacker%27s_Delight&oldid=1384274771
[310]: https://github.com/pschatzmann/fixedpoint-fft
[320]: https://github.com/mborgerding/kissfft
[330]: https://exploit.golf/abh/spc
