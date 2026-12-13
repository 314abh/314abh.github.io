+++
date = '2026-12-05T21:35:26+05:30'
draft = false
title = 'Junction'
description = 'A live blog on my Junction project. Gets updated every night.'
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

For N = 16, Ibex reports ~2,200 to ~3,000 cycles. At best, it does
1,498. That's a baseline for now.

I estimate that my unit can achieve 16-point FFT in less than half the
cycles reported by Ibex without a huge loss in accuracy. I will be
trying that. Also, for the compiler, I chose Lisp as the front-end. In
Lisp, a normal FFT kernel should look something like this:

```lisp
(defun butterfly ()
  (let (((p q k) (fft))
		(ar (ld p)) (ai (ldi p)) (br (ld q))
		(bi (ldi q)) (wr (ld k))
		(wi (ldi k))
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
(loop (shl L (sub L (add 1 UL)))
  (repeat (shl 1 UL) (butterfly)))
```

Above compiles down to:

```
0 -> agu.d
4 -> agu.n
32 -> agu.t
0 -> agu.s
32 -> r0
0 -> agu.seti, 15 -> gcu.llen, r0 -> gcu.loop
0 -> agu.fft
agu.p -> lsu.ld
agu.q -> lsu.ld
lsu.r -> r0, agu.k -> lsu.ld, lsu.r -> bfy.a
lsu.r -> r1, agu.p -> lsu.ldi, lsu.r -> bfy.bf
lsu.r -> r2, agu.q -> lsu.ldi, bfy.r1 -> mac.a
lsu.r -> r0, agu.k -> lsu.ldi, r2 -> mac.mul
lsu.r -> r1, agu.p -> lsu.st, bfy.r0 -> lsu.d
bfy.r1 -> r3, r1 -> bfy.bf, r0 -> bfy.a
lsu.r -> mac.msu, bfy.r1 -> mac.a, bfy.r0 -> lsu.d
r2 -> mac.mul, bfy.r1 -> mac.a, agu.p -> lsu.sti
mac.r -> r0, agu.q -> lsu.st, mac.r -> lsu.d
lsu.r -> mac.mac, r3 -> mac.a
nop
agu.q -> lsu.sti, mac.r -> lsu.d
0 -> gcu.halt
```

It's 8:19pm. I'm so cooked now. I wrote [the compiler][340] in C++ (with an
LLM's help). It turns a Lisp kernel into SPC assembly. I started the assembler,
which turns assembly into the 45-bit instruction words the host loads into the
unit over SPI. I've written a prototype in Python, too, to count cycles. Below
are the functional units I am implementing, btw.

1. alu: arithmetic and logical unit
2. bfy: butterfly unit
3. mac: multiply-accumulate unit
4. lsu: load-store unit
5. agu: address gen. unit
6. gcu: global control unit
7. sio: sample i/o unit

By the way, I realized I can't do N over 16 on my chip. So I'll be
ignoring anything that goes above N = 16. I will write an Assembly
tomorrow. I should be done by noon. That's all for today. I'm signing
off. I will study some FFT optimizations tonight maybe, so that I can
implement them in RTL.

## 8 December

I'm discarding what I've done till now. Now I'm looking for a new problem. I
didn't imagine _looking for a problem_ is gonna be this hard. I read the
TTA paper again to see if I can find anything about optimizing FFTs in
it. Was a bad idea. It's a paper on TTA more than on FFTs or NTTs.

I got frustrated and started to just scribble some FFT problems on my
notebook, thinking I can find some optimization anyway (obviously I
won't be able to but was doing this just to keep my brain working). I
must anyway master FFTs at its heart now (I guess), because this is no
less than a research topic. Just knowing the CPU/computing/electronics
side of things won't help.

Wrote a C++ function to do FFT to see if there are any optimizations
possible in x86_64 Assembly. Of course they are possible, especially in
x86_64. There are too many instructions. One of my friends works on
[high-precision arithmetic][400]. I will discuss with him if he got any
ideas.

```cpp
using Complex = std::complex<float>;

std::vector<Complex> FFT(const std::vector<Complex>& signal)
{
    const std::size_t n = signal.size();
    if (n <= 1) return signal;
    assert(std::has_single_bit(n));

    constexpr auto filter = std::views::stride(2)
        | std::ranges::to<std::vector>();

    const auto evens = signal | filter;
    const auto odds = signal | std::views::drop(1) | filter;

    const std::vector<Complex> ye = FFT(evens), yo = FFT(odds);
    std::vector<Complex> result(n);

    const float angle_step = -2.0f * std::numbers::pi_v<float> /
        static_cast<float>(n);

    for (std::size_t k = 0; k < n / 2; ++k) {
        const Complex w = std::polar(1.0f, angle_step * static_cast<float>(k));
        const Complex t         = w * yo[k];
        result[k]         = ye[k] + t;
        result[k + n / 2] = ye[k] - t;
    }

    return result;
}
```

Apart from that, because I couldn't find much, I decided to just start
reading a [paper written by one of my mentors][410]. The paper is on
NTT, not FFT. Even though NTT is a special case of FFT, there must be
something that I don't know. I will discuss that with my mentor. I think
the paper itself will give me some problem to work on.

## 9 December

Up until now, I was designing a co-processor. I don't know if co-processor is
the right term for it, but what I was designing had its own ISA, a full cycle,
its own compiler-assembler pair, and it was programmable too. So I will call it
a co-processor.

Last night I discussed my progress with my mentors at Lagrange Point and we
noticed that high-performance (to the levels we expected) can't be chased with
our current approach. Reason being existing accelerators for DSP are capable of
giving 100x the performance we achieved.

I've been reading the following papers and am thinking of playing around with
parameters other than plain performance, like configurations or power
consumption:

1. [NTT-SAA: Exploring NTT Acceleration with 2-D Systolic Array Architecture on
   FPGAs][500] (co-authored by Ashwajit Singh, one of my mentors)
2. [A Fully Pipelined FIFO Based Polynomial Multiplication Hardware
   Architecture Based On Number Theoretic Transform][510]

I concluded reading the paper and proposing my plans that mostly revolved
implementing the FIFO architecture while making use of optimizations mentioned
in the NTT-SAA paper. However, Ashwajit raised an important question of
_"Why?"_ Even if we implement this in hardware, a most important question that
remains to be answered is which niche of problems it solves? I must look into
that.

Apart from that, I made the mistake of jumping into implementation again. I
keep jumping to implementation. Nevertheless, I faced some challeneges in
implementation. Most notably, fitting memory on-chip instead of streaming. The
chip won't have enough space for that, even for N = 64. So, I've been looking
up how to find a way to solve this. This problem almost made me give up on this
project.

## 10 December

With the help of my mentors, we were able to converge onto a final design with
the target to maximize NTT throughput per unit time per tile.

Through our project, we wish to present a capable NTT unit with a high
throughput (NTTs per unit time per tile) using a first-in-first-out (FIFO)
based architecture and on-the-fly twiddle generation. We also show that for a
tiny tape-out where pins cap us to 2.7 butterflies per clock, our unit hits
that ceiling and given a less constrainted environment can achieve even higher
throughput.

- We present a method to implement FIFO architecture with one, unified
	pipeline. We trim the FIFO multiplier of the [FIFO architecture paper][510]
	to a single radix-2, delay-commutator pipeline.
- We perform Fermat-prime arithmetic for q = 257. We observe 2^8 ≡ -1 (mod 257).
Hence, modular reduction becomes simple arithmetic compared to Barrett chains
used in the papers. This reduces area cost and shrinks each butterfly.
- We learn from NTT-SAA's on-the-fly twiddle generation unit, and adapt the same
  from systolic cells to pipeline stages of FIFO architecture. This removes
  ROM requirements, saving area.
- We build latch based commutator buffers. Using latches instead of flip flops
	saves us area due to their smaller size. N words implemented as latch based
	ring buffers with pointers, no shift registers.
- We provide a cycle-accurate simulator for software and FPGAs to measure
	performance for the case where we support preloaded operands on an on-chip
	memory. We then illustrate the performance increments against the streamed
	implementation done for the tiny tapeout. This helps us to measure
	performance in case we had on-chip memory available.

## 11 December

Mostly literature read. Attempt to trim down the FIFO architecture to something
that fits at the level of a tape-out. Work on the simulator and model started,
including testing with `cocotb`.

## 12-13 December

I'm sorry for not updating this yesterday. I was busy with design and [writings
of testbenches][610]. Today, I pushed the `cocotb` test files and boilerplate
from simulation. I have only pushed the [modulo arithmetic unit][600] of the
RTL. I am going to push more before I sleep, making sure RTL is complete. Then
some tests, more simulations ... then we can go to layout (hopefully).

[100]: https://archive.is/OhCy8

[200]: https://arxiv.org/abs/1905.08239v1
[210]: https://github.com/janestreet/hardcaml

[300]: https://en.wikipedia.org/w/index.php?title=Hacker%27s_Delight&oldid=1384274771
[310]: https://github.com/pschatzmann/fixedpoint-fft
[320]: https://github.com/mborgerding/kissfft
[330]: https://exploit.golf/abh/spc
[340]: https://exploit.golf/abh/spc/commit/394e7c17e5b82e1fdeb7b8abb9b7c28b2b6184a8

[400]: https://github.com/EpsilonNought117/APAC
[410]: https://par.nsf.gov/servlets/purl/10643295

[500]: https://ieeexplore.ieee.org/document/11196564
[510]: https://arxiv.org/abs/2501.11867v1

[600]: https://exploit.golf/abh/noty/commit/aad46008d39c2107ff9ba5e121a96ef3b93b688c
[610]: https://exploit.golf/abh/noty/commit/e463c7a136ad0d8b1541a2ecf55c8e7426f052f7
