## SystemVerilog Simulation Regions
SystemVerilog divides each simulation timestep into ordered regions to avoid race conditions between the testbench and the DUT. The most relevant ones for clocking blocks are:

```
Timestep N
│
├── Preponed region   ← inputs are SAMPLED here (#1step before Active)
│
├── Active region     ← DUT combinational logic, non-blocking RHS evaluated
│
├── NBA region        ← non-blocking assignments (<=) take effect
│
├── Observed region   ← clocking block outputs are made visible
│
└── Reactive region   ← testbench procedural code resumes after @(cb)
```

> **#1step** is a special SystemVerilog delay that means "one simulation step before the current time", which effectively places the sample in the **Preponed** region — before any Active logic has run for that timestep. This guarantees a glitch-free, stable sample of the DUT outputs.

---

## The Clocking Block

```systemverilog
clocking cb @(posedge clk);
   default input #1step output;
   output dsp_data_out, dsp_data_in_ready, dsp_data_out_valid;
   input  dsp_data_in, dsp_enable, dsp_reset, dsp_mode, dsp_data_in_valid,
          dsp_data_out_ready, dsp_coeff_data, dsp_coeff_addr, dsp_coeff_we;
endclocking
```

| Direction | Who drives it | Skew | When it happens |
|---|---|---|---|
| `output` (TB → DUT) | Testbench | none (`#0`) | NBA region of the **current** posedge |
| `input` (DUT → TB) | DUT | `#1step` | Preponed region of the **current** posedge |

Key behaviours:

- `cb.signal <= value` — the value is driven onto the DUT input at the **NBA region of the same posedge** where the statement executes.
- `cb.signal` (read) — returns the value sampled at the **Preponed region of the same posedge**, i.e. what the DUT was outputting just before the clock edge arrived.
- `@(dsp_if.cb)` — suspends the testbench until the **next posedge**, resuming in the Reactive region.

---

## Why Two Cycles Are Needed Before Sampling

```systemverilog
      $display("Test 9: Verifying DSP result captured and readable via AXI");


      // DSP is currently in WAIT_RESULT; deliver a result
      dsp_if.cb.dsp_data_out <= 32'h00001234;
      dsp_if.cb.dsp_data_out_valid <= 1;

      repeat(2) @(dsp_if.cb); 
          
      // dsp_data_out_ready must be pulsed for exactly one cycle
      t9_dsp_data_out_ready: assert (dsp_if.cb.dsp_data_out_ready == 1) 
         else $error("dsp_data_out_ready should be 1 on result capture cycle");

      @(dsp_if.cb);
      t9_dsp_data_out_ready_deassert: assert (dsp_if.cb.dsp_data_out_ready == 0) 
         else $error("dsp_data_out_ready should be 0 one cycle after capture");

      dsp_if.cb.dsp_data_out_valid <= 0;
```


When the testbench drives an output and then immediately reads back an input response, at least **two posedges** must elapse:

```
Cycle N    TB drives valid=1 (NBA region)
           DUT sees valid=1 on its input

Cycle N+1  DUT registers the input on its flip-flops
           DUT combinationally asserts ready=1

Cycle N+2  Preponed region samples ready=1 ← first reliable read
```

If the testbench only waits one cycle, the CB samples `ready` in the **Preponed region of cycle N+1**, which is *before* the DUT's NBA assignments for that cycle have taken effect — so it would still see the old value.

---

### Step-by-step breakdown

**0 ns** — Testbench begins Test 9. Executes the drive statements:

```systemverilog
dsp_if.cb.dsp_data_out       <= 32'h00001234;  // scheduled for NBA@0ns
dsp_if.cb.dsp_data_out_valid <= 1;             // scheduled for NBA@0ns
```

**0 ns (NBA region)** — Both values land on the DUT inputs.

**0 ns → 10 ns** — `repeat(2) @(dsp_if.cb)` suspends the testbench. First wait begins.

**10 ns (Preponed)** — CB samples `ready`. DUT has only seen `valid` for one cycle; its registers have not yet responded. Sample returns `0`.

**10 ns (Active/NBA)** — DUT flip-flops update; DUT internal state registers `valid=1`.

**10 ns → 20 ns** — Second wait of `repeat(2)`.

**20 ns (Preponed)** — CB samples `ready`. DUT has now had a full cycle to process `valid=1` and assert `ready`. Sample returns `1`.

**20 ns (Reactive)** — Testbench resumes. First assert executes:

```systemverilog
t9_dsp_data_out_ready: assert (dsp_if.cb.dsp_data_out_ready == 1) // PASS
```

**20 ns → 30 ns** — `@(dsp_if.cb)` suspends testbench for one more cycle.

**30 ns (Preponed)** — CB samples `ready`. DUT has deasserted it after one pulse. Sample returns `0`.

**30 ns (Reactive)** — Testbench resumes. Second assert executes:

```systemverilog
t9_dsp_data_out_ready_deassert: assert (dsp_if.cb.dsp_data_out_ready == 0) // PASS
```

Then `valid` is driven back to `0`:

```systemverilog
dsp_if.cb.dsp_data_out_valid <= 0;  // NBA@30ns
```

---

## Key Takeaways

- Always use `cb.signal <= value` (non-blocking) to drive clocking block outputs — never blocking `=`.
- Reading `cb.signal` gives you the **Preponed sample of the current cycle**, not the next.
- `@(cb)` advances exactly **one full clock cycle**.
- Between driving a signal and reliably reading the DUT's response, always wait **at least two cycles** to avoid sampling in the Preponed region before the DUT's NBA updates have settled.
- `repeat(N) @(cb)` is a clean shorthand for waiting N clock cycles.

## Example of code of the execution in the same time slot

```systemverilog
integer NUM = 10; // Global Variable Accessible TO Both Verilog Top Block and SystsemVerilog Program Block

program top_p;
  
  
  initial
  begin
    $display( "%d | Post NBA Region Value", NUM );
    
    NUM = 100;
    
    NUM <= 50; // Will update the RHS in NBA
    
    $display( "%d | Re-Active Region", NUM );
  end
  
  initial
  begin
    #0;
    NUM = 70;
    $display( "%d | Re-Inactive Region (because of the #0)", NUM );
  end
  
  initial
  begin
    #1;
    $display( "%d | After Re-NBA Region (printing this in the next time step)", NUM );
  end
  
endprogram

module top;
  
  initial
  begin
    NUM <= 30; // Will update the RHS in NBA
    
    $display( "%d | Active Region", NUM );
  end
  
  initial
  begin
    #0;
    NUM = 20;
    $display( "%d | Inactive Region (because of the #0)", NUM );
  end
  
endmodule
```
