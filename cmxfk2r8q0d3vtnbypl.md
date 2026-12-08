---
title: "Why Blockchains Walked Away from the Standard Curves, and Why They're Doing It Again in Post-Quantum"
datePublished: Tue Dec 08 2026 19:24:31 GMT+0000 (Coordinated Universal Time)
cuid: cmxfk2r8q0d3vtnbypl
slug: why-blockchains-walked-away-from-the-standard-curves
tags: elliptic-curves, cryptography, blockchain, post-quantum

---

In 2008 Satoshi had a perfectly respectable elliptic curve available. NIST P-256 was the government standard, used by browsers, banks and militaries. Bitcoin went with secp256k1 instead, a curve almost nobody used, and Satoshi never explained why.

I've spent the last few weeks learning how curves actually get evaluated for security. Once the checks made sense, that choice stopped looking random. It looks like the first move in a habit crypto has kept ever since: don't trust numbers you can't explain.

Then, in the first week of December, the ground shifted. More on that later. First the basics.

## The basics

A curve is a handful of public numbers: a prime p, an equation y² = x³ + ax + b, and a starting point G. Your private key is a number k. Your public key is Q = k·G, which means G added to itself k times.

Adding points scrambles the coordinates. The multiples of G jump around with no pattern you can see. So the whole system rests on one question: if I give you G and Q, can you find k?

Call n the number of points G hits before it loops back to the start. On a good curve, the best attack (Pollard's rho) needs about √n steps. That's where "bits of security" comes from. It counts the work of the best known attack, not the length of the key. A 256-bit curve has n around 2^256, so the attack costs about 2^128 steps. No computer on Earth gets close.

So rule 1 is boring: n has to be huge. Every other rule asks a sharper question. Is there a shortcut that beats √n?

## Eight rules, eight shortcuts

Here's the whole checklist up front. The first four are about math, the next two about code, and the last two about whether the designer could have cheated.

1. n is huge (stops plain guessing)
2. n has one huge prime factor (stops Pohlig–Hellman)
3. The embedding degree isn't small (stops the MOV pairing attack)
4. The number of points isn't exactly p (stops Smart's attack)
5. Incoming points get validated (stops invalid-curve attacks)
6. k·P runs in constant time (stops timing leaks)
7. Parameters are rigid (stops a designer shopping for a weak curve)
8. No secret relationships between points (stops Dual_EC-style trapdoors)

### Rule 2: one huge prime factor

Say n is enormous but built from small primes, n = 3 × 5 × 7 and so on. Multiply both sides of Q = k·G by n/3. The new point G′ = (n/3)·G only has three multiples before it wraps around, so you try all three and learn k mod 3. Do the same for 5, 7 and the rest. The Chinese Remainder Theorem glues the remainders back into k.

The work depends on the biggest prime factor, not on n. A 2^256 group made of tiny primes falls in seconds.

A small factor on its own doesn't hurt much. If n = 2 × p with p a 255-bit prime, the 2 gives away one bit of k and the p part still costs about 2^127.5. That's why curves come with a small "cofactor" and put G inside the big prime piece.

### Rule 3: don't let the problem escape into a field

Quick detour. RSA publishes N = p × q and an exponent e, usually 65537. The private key d satisfies e·d ≡ 1 mod (p−1)(q−1). If you know p and q you can compute d. If you only know N, you can't. Classic Diffie–Hellman is similar but uses discrete logs in ordinary numbers: find k from g^k mod p.

Both need around 3072-bit keys for 128-bit security, and the reason is that ordinary numbers factor. Index calculus collects lots of values g^x that happen to split into small primes, solves for the logs of those primes like a system of linear equations, and then reads off the answer. Curve points don't factor into anything, so the trick doesn't work on them. That's the whole reason 256-bit curves are enough.

Some curves have a pairing, a map with e(aP, bR) = e(P, R)^(ab). Feed it your public key and the curve problem turns into y = g^k inside a finite field F(p^k), where index calculus works again.

How much that hurts depends on the embedding degree k, the smallest k where n divides p^k − 1. The target field is roughly 256 × k bits. At k = 1 or 2 you land in a 256 to 512-bit field and the curve is broken. At k = 12 you land around 3000 bits, which is still fine. A random curve has k near 2^256, and the field is too big to write down a single element of, so the attack goes nowhere.

Random curves pass this automatically. Supersingular curves (k ≤ 6) don't. Pairing curves like BLS12-381 pick k = 12 on purpose, because pairings are what make signature aggregation work, and then size p so that p^12 stays out of reach.

### Rule 4: the curve that looks perfect

Hasse's theorem says a curve over F_p has p + 1 − t points, with |t| ≤ 2√p. If t = 1, the count is exactly p. That curve can have prime order and a huge embedding degree, pass rules 2 and 3, and still break instantly.

Here's why. On a curve, multiples of G look random. On y² = x³ + 2x + 2 mod 17 with G = (5, 1), the multiples go (5, 1), (6, 3), (10, 6), (3, 1), (9, 16), (16, 13), (0, 6). If I hand you (0, 6), you have to walk the list to find k = 7. Plain numbers are trivial by comparison: multiples of 7 go 7, 14, 21, and if I hand you 35 you divide and get 5.

Smart's attack uses p-adic numbers to translate curve points into plain numbers mod p. Q = k·G becomes q = k·g, and k is one division away.

It only works when the count is exactly p, because the translation always lands in numbers mod p. Picture mapping a 3-hour clock onto a 5-hour clock while keeping addition consistent. Three steps on the first clock bring you back to zero, so three times f(1) has to be zero mod 5, which forces f(1) = 0. Everything maps to zero. A curve with any other point count does the same: every point becomes 0, and Q = k·G turns into 0 = k·0, which tells you nothing. Being close to p is normal. Being exactly p is the trap.

### Rules 5 and 6: good math, bad code

In ECDH, Alice publishes A = a·G, Bob publishes B = b·G, and each multiplies their own secret by the other's point to get ab·G. Alice controls G and A. She doesn't control B. Someone pretending to be Bob can send her anything.

Now look at the point-doubling formula: λ = (3x² + a) / 2y. The curve constant b never shows up. So if Alice's code doesn't check that B is actually on her curve, it will happily do math on whatever curve the attacker picked.

A toy run makes it concrete. Say Alice's secret is k = 23.

1. The attacker tries values of b′ until some fake curve has a point count with a small factor, like 40 = 5 × 8. Take any point R on it, and P′ = 8·R has order 5.
2. Alice computes 23·P′. Since P′ loops every five steps, that's just 3·P′.
3. Alice uses the result as a key and replies. The attacker tries all five possible keys and one of them decrypts. Now they know k mod 5 = 3.
4. Points of order 7 and 11 give k mod 7 = 2 and k mod 11 = 1.
5. The CRT gives the only number under 385 that fits: 23.

At full size you need small primes whose product beats 2^256. The primes up to about 180 get there, so roughly forty fake points and forty messages recover a real key. It's Pohlig–Hellman again, on a curve the attacker chose.

The attack needs feedback, some response that depends on k·P′. But key exchange exists so the key gets used, so there's almost always feedback. The real fix is to check y² = x³ + ax + b before doing anything. That check only touches public values, so it can fail fast and loud without leaking a thing.

The multiplication k·P is different. It does touch the secret, so if it takes slightly longer for some bits of k, enough timing measurements reveal the key. That step has to run in constant time.

### How Curve25519 makes those mistakes harmless

X25519 only sends the x-coordinate. For any x, x³ + Ax² + x mod p is either a square (x is on the curve) or not (x is on its "twist", a sister curve). So an attacker gets exactly two curves to pick from instead of unlimited fake ones.

Both were chosen to be strong. The curve has 8 times a 252-bit prime points, and the twist has 4 times a 253-bit prime. Whichever one the attacker lands on, they only learn k mod 8 or k mod 4.

Then X25519 clears the bottom three bits of the secret, so k is always a multiple of 8. A multiple of 8 times a point of order 8 is always the point at infinity. Every key gives the same answer, so even that last sliver leaks nothing. It also sets the top bit, so every key has the same length.

The Montgomery ladder does one addition and one doubling per bit no matter what the bit is, and swaps registers with arithmetic instead of an if. Constant time comes almost free.

This is my favorite part of the whole subject. Curve25519 doesn't just have good math. It assumes implementers will screw up and makes the common screwups harmless.

## Could the designer have cheated?

Rules 1 through 6 are public. Anyone can check them. A backdoor needs a weakness only the designer knows about.

Suppose a designer knows a secret attack that breaks one curve in a million. They generate a million candidates, keep a weak one that passes every public check, and publish it. Only they can break it.

P-256 tried to rule this out. Its constant b came from hashing a seed, and you can't pick a hash output. The problem is the seed. It came from the NSA with no explanation.

Think of dice. "I rolled a six, I couldn't have chosen it" means nothing if I could roll a thousand times in private and show you my favorite. An unexplained seed is an unknown number of rolls.

Curve25519 handles this by leaving nothing to choose. p = 2^255 − 19 for fast arithmetic, and A = 486662 because it's the smallest value that meets the stated requirements. Anyone can rerun the reasoning and get the same curve. Brainpool uses digits of π for the same reason. The point isn't randomness. It's being able to see there was only one roll.

### Dual_EC_DRBG: when it actually happened

Dual_EC_DRBG was a random number generator built on P-256 with two fixed points, P and Q. Each round it output the x-coordinate of s·Q (minus 16 bits) and moved its internal state to the x-coordinate of s·P.

If whoever picked the points knew a number d with P = d·Q, one output was enough. Rebuild s·Q by guessing the 16 missing bits, multiply by d, and you get s·P, which is the next internal state. From there every future "random" number is predictable, keys included.

The nasty part: on a prime-order curve, some d with P = d·Q always exists. The only question is whether someone knows it, and you can't tell by looking. Honest points and backdoored points look identical. Telling them apart is the discrete log problem itself.

Researchers flagged the possibility in 2007. The Snowden documents in 2013 suggested it was deliberate, and RSA's BSAFE library had shipped it as the default. In 2015 Juniper firewalls turned up running it with Q swapped for someone else's point. NIST withdrew it.

The fix is to derive points by hashing a public string, so even the designer would need to solve ECDLP to learn d. The broader lesson is uncomfortable. You can't audit a backdoor like this from the numbers. You can only audit how the numbers were made.

## Bitcoin's bet

secp256k1 comes from SEC 2, an industry document from 2000. Its equation is y² = x³ + 7. That's it.

With a = 0 and b = 7 there's no seed and no hash, nothing that suggests anyone searched through options. Compare P-256's b, a 256-bit number that came out of an unexplained seed.

The a = 0 structure also brings an "endomorphism", an extra shortcut that speeds up signature verification when it's implemented well. That matters when every node checks every transaction.

Satoshi never said why. But the dates are interesting. The Dual_EC worry went public in 2007, the year before the whitepaper, and Snowden came six years later.

## Where everyone else went

Almost no major chain ended up on the NIST curves.

* **secp256k1:** Bitcoin and Ethereum accounts. Rigid constants, fast verification.
* **Ed25519 (Curve25519):** Solana, Cardano, Monero and plenty more. Rigid, twist-secure, easy to get constant-time.
* **BLS12-381:** Ethereum consensus and Zcash. Pairing-friendly on purpose, so thousands of signatures compress into one.
* **Pallas/Vesta:** Zcash's Halo 2. A matched pair built for recursive zero-knowledge proofs.

A good curve still isn't the whole story. Ed25519 has 8 times as many points as its main group, and in 2017 Monero found a bug where that extra structure would have allowed unlimited double-spends. They fixed it before anyone exploited it, but the protocol on top still has to handle the parameters with care.

## December 2026: what if √n becomes ∛n?

Back to bits of security. The best attack costs √n, so a 256-bit curve gives 2^(256/2) = 2^128. That "divide by two" is the whole margin.

If someone found an attack costing the cube root instead, the same curve drops to 2^(256/3), about 2^85. Here's what that would mean:

* **secp256k1** (Bitcoin, Ethereum accounts): 128 to about 85 bits
* **Ed25519** (Solana, Cardano, Monero): 126 to about 84
* **BLS12-381** (Ethereum consensus, Zcash): 127 to about 85, maybe less
* **P-256** (TLS, banks, passkeys): 128 to about 85
* **P-384** (government systems): 192 to about 128

The gap between 2^128 and 2^85 is a factor of roughly ten trillion. 2^128 is out of reach for everyone. 2^85 is out of reach for you and me, but not obviously for a government.

This stopped being hypothetical in the first week of December.

* **Dec 2:** the NSA, CISA and the White House cyber office said US AI companies had disclosed discoveries affecting some cryptography in use, while saying the threat wasn't immediate or widespread. The NSA's guidance kept P-384 and P-521 and left out the smaller curves.
* **Dec 3:** Ethereum researcher Justin Drake posted that AI had found an improved classical attack on elliptic curve discrete log. He named secp256k1, said the pairing curves BLS12-381 and BN254 were more exposed, and floated 2^(n/3) as one possibility while stressing the runtime wasn't public.
* **Dec 3:** Google said Chrome will stop trusting P-256 certificate authority keys on March 15, 2027.
* **Dec 5:** Anthropic and OpenAI said their unreleased models had found long-standing weaknesses in some cryptography. No algorithm named. NIST's post-quantum standards unaffected. Both moved their own migration up to the first half of 2027.

The cube-root number itself is still a rumor. No paper, no algorithm, no broken key. Lukasz Olejnik spent a weekend testing known attack routes and couldn't get any of them to 2^80–2^85. Benedikt Bünz estimated a single key would still cost over $12 million even at 2^85. Rob Joyce, who used to run cybersecurity at the NSA, said elliptic curve crypto is still solid.

Here's what bothers me. Everything above was about trust, picking curves nobody could have rigged. A general attack doesn't care. If it works on elliptic curves as a class, the rigid NSA-free curves fall exactly as fast as P-256. The only thing that helps is margin, and secp256k1 and Ed25519 were sized for exactly 128 bits with nothing to spare. P-384 would still be sitting near 128.

Blockchains spent seventeen years guarding against a rigged curve. The bigger problem might be a thin margin.

## The same instinct, post-quantum

The post-quantum migration is replaying the secp256k1 choice. NIST's main signature standard is ML-DSA, built on structured lattices. Blockchains keep reaching for hash-based signatures instead. Ethereum plans to replace validator BLS signatures with leanXMSS. Bitcoin developers have proposed SLH-DSA as an emergency fallback.

One correction to how this usually gets framed: XMSS is standardized (RFC 8391, NIST SP 800-208), and SLH-DSA is FIPS 205. What chains are walking away from is the lattice pick, and in Ethereum's case the standard parameters too.

I count four reasons.

**First, fewer assumptions.** A hash-based signature is exactly as secure as its hash function. No algebraic structure, nothing extra to believe. Bitcoin already bets everything on SHA-256, so a SHA-256-based signature adds no new trust. It's y² = x³ + 7 again: the fewer things you have to believe, the fewer things can break.

**Second, structured math just took two hits.** On November 30, Anthropic published papers with an AI-found quantum algorithm for some structured-lattice problems behind ML-KEM and ML-DSA. At real key sizes it's far slower than existing attacks, and Anthropic still rates both standards highly, but it said its long-term confidence in structured lattices went down. The independent review panel told standards bodies to stop leaning on a single mathematical foundation. Then the elliptic curve news landed. Same direction both times: AI is getting good at finding shortcuts in structured math. Bitcoin developer Ethan Heilman had listed an AI-driven math breakthrough as a reason for a hash-based fallback back in February.

**Third, blockchains can handle state.** XMSS's big drawback is that every one-time key may only sign once, so you have to track which ones you've used. Reuse one and you leak the secret. For most systems that's scary bookkeeping. A validator already signs once per numbered slot, so the slot number is the state. Ethereum's design gives each key 2^32 epochs, each with its own one-time key. The risk doesn't disappear, though. It moves from math to operations. Restore a validator from an old backup, sign the same epoch twice, and you're in trouble.

**Fourth, aggregation forces a custom design.** BLS let Ethereum squash thousands of signatures into one. Nothing post-quantum does that natively, so the plan is to aggregate XMSS signatures with recursive SNARKs. Proving thousands of hashes inside a SNARK is only practical with a SNARK-friendly hash like Poseidon, so leanSig uses Poseidon instead of SHA-256. That's the main reason it departs from standard XMSS.

I'd flag the irony there. Poseidon is an algebraic hash, built from field arithmetic so proofs are cheap. It's much younger than SHA-256 and has more structure, which is the exact property this whole piece treats as risk. Ethereum is giving back some of the "minimal assumptions" win to get aggregation.

And everything gets bigger. ML-DSA needs at least 3,732 bytes for key plus signature. Hash-based public keys can be as small as 32 bytes, but the signatures are large. Ethereum's per-vote signatures land around 2 to 5 KB, versus 96 bytes for BLS today. Chains are choosing to pay in bytes instead of assumptions.

## Caveats

Nobody has published a break of P-256. Until this month, avoiding it was a pure trust call. Now Chrome is phasing out P-256 CA keys anyway, so moving off it is becoming a practical requirement whether or not an attack ever goes public.

secp256k1 isn't perfect either. It's a classic Weierstrass curve, so implementations have to validate points and fight to stay constant-time. The same structure that speeds it up also gives attackers a small, known speedup. Curve25519 was built to make those mistakes harmless. secp256k1 wasn't.

Most real losses come from code, not curves. Reused or biased nonces, missing point checks and timing leaks have cost far more than any curve weakness ever has.

And a big enough quantum computer running Shor's algorithm breaks every elliptic curve, whatever the parameters.

## Where I've landed

A secure curve needs three things: math with no shortcuts, a design that makes the obvious mistakes harmless, and parameters nobody could have rigged. You can check the first two on a laptop. The third you can only judge by asking where the numbers came from.

Blockchains took "don't trust a central authority" and applied it to their own foundations. If you can't explain a constant, don't build a trillion-dollar system on it. December added the second half: even when you can explain every constant, leave yourself some margin.

I'm still learning this, so corrections are very welcome. If you want to try it yourself, the two exercises below take about ten minutes.

## Try it yourself

### Lab 1

Here are four toy curves y² = x³ + ax + b over p = 1019. Pretend each one is scaled up to 256 bits and decide which you'd trust.

| Curve | a | b | Points | Embedding degree |
|---|---|---|---|---|
| A | 3 | 23 | 1018 = 2 × 509 | 1 |
| B | 1 | 23 | 1031, prime | above 100 |
| C | 5 | 33 | 1019, prime | above 100 |
| D | 1 | 2 | 1080 = 2³ × 3³ × 5 | 2 |

### Lab 2

On curve D, G = (5, 344) has order 540 = 4 × 27 × 5. (The group isn't one big cycle, so no point reaches all 1080.) Given Q = (234, 946), find k.

1. For each q in 4, 27 and 5, compute Gq = (540/q)·G and Qq = (540/q)·Q.
2. Try j = 0, 1, 2 and so on until j·Gq = Qq. That j is k mod q.
3. Combine the three remainders with the CRT.

Worst case is 4 + 27 + 5 = 36 tries instead of 540. At 256 bits, that's the difference between instant and impossible.

<details>
<summary>Lab 1 answers</summary>

A fails rule 3, since the pairing lands right back in F_p (the factor of 2 is harmless). B passes everything. C fails rule 4, because 1019 points is exactly p. D fails rule 2, with 5 as its biggest prime factor. C is the sneaky one. It looks perfect in two columns.

</details>
