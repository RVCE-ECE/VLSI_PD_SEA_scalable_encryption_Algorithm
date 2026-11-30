# SEA-24/4: a lightweight block cipher in one Tiny Tapeout tile

A hardware implementation of **SEA(24,4)**, the smallest member of the *Scalable Encryption
Algorithm* family, taped out on **Tiny Tapeout SKY26e** (SkyWater Sky130) in a single 1×1 tile.

- 24-bit block, 24-bit key, 29 rounds
- **Encrypts and decrypts** with one shared datapath
- One cipher round **and** one key-schedule round per clock cycle (29 cycles per block)
- Round keys are generated **on the fly**; no key storage beyond the 24-bit key register
- Serial load and read-out, so it needs only 4 input pins and 8 output pins
- Verified against a bit-exact Python reference model written from the original paper

> **Security note.** A 24-bit block and key are far too small to be secure. This project
> demonstrates how compact a real lightweight cipher can be in silicon. It is not a production
> cryptosystem.

## Background

SEA (Standaert, Piret, Gershenfeld, Quisquater, CARDIS 2006) is a parametric Feistel cipher designed
for small embedded devices. SEA(n,b) takes a block and key of `n` bits and works on `b`-bit words.
This design uses `b = 4` and `n = 6b = 24`, so each half-block has three 4-bit words.

Everything in a round is cheap in hardware: XOR, 4-bit modular addition, a 3-bit S-box applied
bit-sliced across three words, a word rotation and a bit rotation.

```
Encrypt round:  R' = WordRot(L)  XOR  BitRot( Sbox( R + K ) )      L' = R
Decrypt round:  R' = WordRot^-1( L XOR BitRot( Sbox( R + K ) ) )   L' = R
Key round:      KR' = KL XOR WordRot( BitRot( Sbox( KR + C(i) ) ) )   KL' = KR
```

The key schedule runs forward for 14 rounds, swaps the key halves, then runs the same operation
back down, so the key registers return to the master key (halves swapped) when a run ends. The
decrypt direction uses the same key schedule and key order, which is why one datapath is enough.

## Pinout

| Pin | Direction | Name | Function |
|---|---|---|---|
| `ui[0]` | in | SIN | Serial data in, MSB first |
| `ui[1]` | in | SHIFT_EN | `1` = shift the 48-bit chain by one bit per clock |
| `ui[2]` | in | START | Pulse (with SHIFT_EN = 0) to begin the operation |
| `ui[3]` | in | DEC | `0` = encrypt, `1` = decrypt; sampled on the START clock |
| `uo[0]` | out | SOUT | Serial data out (MSB of the chain) |
| `uo[1]` | out | BUSY | High while a run is in progress |
| `uo[2]` | out | DONE | High when a run has finished; cleared by the next shift or start |
| `uo[7:3]` | out | ROUND | Current round number, 5 bits (debug) |

All `uio` pins are unused. Shifting or START while `BUSY` is high is ignored.

## How to use it

The state is one 48-bit shift chain `{KL, KR, L, R}`, loaded and read through `SIN` and `SOUT`.

1. **Reset.** Hold `rst_n` low for a few clocks, then release.
2. **Load.** Hold `SHIFT_EN = 1` for **48 clocks**, sending the 24 key bits first and then the 24
   plaintext bits, MSB first.
3. **Run.** Set `SHIFT_EN = 0`, set `DEC`, and pulse `START` for one clock. `BUSY` is high for 29
   clocks, then `DONE` goes high.
4. **Read.** Hold `SHIFT_EN = 1` for **48 clocks**, sampling `SOUT` before each clock edge.
   - The first 24 bits are the key registers: the master key with its two 12-bit halves swapped.
     This is a handy built-in sanity check.
   - The last 24 bits are `L_nr & R_nr`. The SEA ciphertext `C = R_nr & L_nr` is these 24 bits with
     the two 12-bit halves swapped.

To **decrypt**, load the key and then the ciphertext `C` (in the paper's order) in place of the
plaintext, set `DEC = 1`, and run the same steps. The last 24 bits read out again have their halves
swapped relative to the plaintext.

### Worked example (hex)

| Operation | Key | Input | Last 24 bits read out | Result |
|---|---|---|---|---|
| Encrypt | `123456` | plaintext `ABCDEF` | `337043` | ciphertext `043337` |
| Decrypt | `123456` | ciphertext `043337` | `DEFABC` | plaintext `ABCDEF` |

## Verification

| Check | Result |
|---|---|
| Python reference model: S-box equals the paper's table | pass |
| Python reference model: `decrypt(encrypt(P)) == P` on 20,000 random pairs | pass |
| cocotb: encrypt against the model (known and random vectors) | pass |
| cocotb: decrypt against the model | pass |
| cocotb: encrypt on the chip, feed the ciphertext back with `DEC = 1`, recover the plaintext | pass |
| cocotb: inputs during `BUSY` do not disturb a run | pass |
| Gate-level simulation of the hardened netlist | run by the `test` workflow |

The reference model (`test/sea_ref.py`) follows the paper's pseudo-code literally, including the
mid-schedule key-half switch. The cocotb tests drive and sample the pins 1 µs after each clock edge,
so they behave the same in RTL and gate-level simulation.

Run the tests locally (needs Icarus Verilog):

```bash
cd test
pip install -r requirements.txt
make
```

## Implementation results

Pre-layout synthesis (Yosys, Sky130 HD, typical corner), for this 24/4 build:

| Metric | Value |
|---|---|
| Cells | 428 |
| Area | about 3,660 µm² |
| NAND2-equivalents | about 975 |
| Flip-flops | about 56 (48 state, 5 round counter, 3 control) |

The authoritative post-layout numbers (cell count, utilisation, timing) are in the summary of the
**`gds`** GitHub Action, which hardens the design with LibreLane.

### Scaling

The core is parameterised by the word size `B` (the block and key are `6B` bits). Setting `B = 8`
gives **SEA(48,8)** with 51 rounds and a 96-flop state. A hardened SEA(48,8) build came out at about
1,040 cells and 66% utilisation in one tile. The 24/4 version in this repository is the smaller option.

## Repository layout

| Path | Contents |
|---|---|
| `src/project.v` | RTL: `sea_core` (the cipher) and the Tiny Tapeout top level |
| `test/test.py` | cocotb tests |
| `test/sea_ref.py` | Python reference model of SEA |
| `test/tb.v`, `test/Makefile` | Testbench wrapper and simulation flow |
| `docs/info.md` | Datasheet text for the Tiny Tapeout site |
| `info.yaml` | Project metadata and pinout |
| `.github/workflows/` | CI: `test`, `gds`, `docs`, `fpga` |

## Reference

F.-X. Standaert, G. Piret, N. Gershenfeld, J.-J. Quisquater, *SEA: a Scalable Encryption Algorithm
for Small Embedded Applications*, CARDIS 2006.

## Credits

We gratefully acknowledge the Center of Excellence (CoE) in Integrated Circuits and Systems (ICAS)
and the Department of Electronics and Communication Engineering (ECE), RV College of Engineering,
for the resources and guidance. Thanks to Dr. H V Ravish Aradhya (HoD, ECE), Dr. K R Usha Rani
(Associate Dean, PG), Dr. K S Geetha (Vice Principal) and Dr. K N Subramanya (Principal) for their
support of this Tiny Tapeout SKY26E submission.

## License

Apache-2.0
