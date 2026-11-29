# Lesson 12 — Clock basics and peripheral clock gating

## Today's goal

Understand two different ideas:

1. The **system clock** sets the pace for the CPU and many peripherals.
2. **Peripheral clock gating** allows a peripheral module to receive its clock.

We will enable the Timer 0 module, but we will not make it count yet.

## Before you begin

Your linker file says Timer registers are peripheral addresses. But before software can use those registers, the Timer module needs a clock.

Predict: Does enabling Timer 0's clock make its counter start counting?

## Clock source and clock rate

A clock is a repeating signal that provides timing. The frequency tells us how many cycles occur each second:

```text
1 MHz = 1,000,000 cycles per second
```

The TM4C123GH6PM has an internal oscillator called **PIOSC**. After a hardware power-on reset, the system clock uses PIOSC at 16 MHz, unless startup or application code changes the clock configuration. The datasheet lists the PIOSC accuracy as ±1% when calibrated and ±3% across temperature.

Your Lesson 7 and Lesson 9 code does not intentionally configure the system clock, so it normally uses this reset setting. A different project can change it. Before calculating real timing, check the project code or clock configuration rather than assuming the reset value.

At 16 MHz, one clock cycle is:

```text
period = 1 / frequency
       = 1 / 16,000,000 seconds
       = 62.5 nanoseconds
```

The frequency is the starting point for timer calculations. Later, we will configure timer registers and turn a desired time into a count.

## Clock gating is a separate control

The system clock can be running while a specific peripheral is still clock-gated. Think of the system clock as the source and each peripheral's clock gate as a switch.

For Timer 0:

1. Set bit 0 in `SYSCTL_RCGCTIMER` to request its clock.
2. Wait until bit 0 in `SYSCTL_PRTIMER` says Timer 0 is ready.
3. Then configure Timer 0's registers.

Enabling the clock does **not** configure the timer mode, load a count, or start the counter. It only makes the module accessible and clocked.

## Register addresses

System Control base is `0x400FE000`.

| Register | Address | Address calculation | What we do |
|---|---:|---|---|
| `SYSCTL_RCC` | `0x400FE060` | `0x400FE000 + 0x060` | Holds system clock source and divider configuration |
| `SYSCTL_RCGCTIMER` | `0x400FE604` | `0x400FE000 + 0x604` | Set bit 0 to enable the Timer 0 clock in Run mode |
| `SYSCTL_PRTIMER` | `0x400FEA04` | `0x400FE000 + 0xA04` | Wait until bit 0 reports that Timer 0 is ready |

Timer 0 is selected by bit 0. Timer 1 is bit 1, Timer 2 is bit 2, and so on for the 16/32-bit general-purpose timers.

`SYSCTL_RCGCTIMER` is read/write. We use `|=` to set Timer 0's bit without changing the other timer clock bits. `SYSCTL_PRTIMER` is read-only status.

## The code

Replace `main.c` with this small clock-gating check:

```c
#include <stdint.h>

#define SYSCTL_RCGCTIMER_R \
    (*((volatile uint32_t *)0x400FE604u))
#define SYSCTL_PRTIMER_R \
    (*((volatile const uint32_t *)0x400FEA04u))

#define TIMER0_CLOCK (1u << 0)

volatile uint32_t timer0_ready;

int main(void)
{
    SYSCTL_RCGCTIMER_R |= TIMER0_CLOCK;

    while ((SYSCTL_PRTIMER_R & TIMER0_CLOCK) == 0u)
    {
    }

    timer0_ready = 1u;

    while (1)
    {
    }
}
```

The first write requests the Timer 0 clock. The loop waits for hardware to report ready. The program does not write any Timer 0 registers and does not start a timer.

## CCS steps

1. Open your CCS project. Replace `main.c` with the example and save.
2. Build the project and check for errors.
3. Start **Debug As → Code Composer Debug Session**.
4. Add `timer0_ready` to **Watch**.
5. Set a breakpoint on `timer0_ready = 1u;`.
6. Resume. CCS should stop at the breakpoint after the ready loop completes.
7. Step over once. `timer0_ready` should become `1`.

You can inspect `SYSCTL_RCGCTIMER` at `0x400FE604` and `SYSCTL_PRTIMER` at `0x400FEA04` in the Memory Browser. Bit 0 should be set in both after Timer 0 is enabled and ready.

## DriverLib comparison

The equivalent DriverLib clock setup is:

```c
SysCtlPeripheralEnable(SYSCTL_PERIPH_TIMER0);
while (!SysCtlPeripheralReady(SYSCTL_PERIPH_TIMER0))
{
}
```

These calls gate and check the module clock. They do not configure or start a timer.

## The simple model

- **System clock:** the timing source and its frequency.
- **Peripheral clock gate:** a switch that allows a specific module to receive a clock.
- **Peripheral ready:** confirmation that the module is accessible after enabling.
- **Timer configuration:** a separate step; we have not done it yet.

## Questions we discussed

### Does enabling the clock start Timer 0?

**Prediction and answer:** No. Enabling the peripheral clock makes Timer 0 accessible. The timer still needs its mode and load value configured, then its enable control set before it counts.

### Does a CPU clock have to be a square wave?

**Question:** Must the CPU clock be a square wave, or could a sine or sawtooth waveform be used?

**Answer:** The digital logic inside the CPU uses a clock with clean logic-level transitions. An external clock source can start as a different waveform, but the MCU's clock input must be designed to accept it and produce reliable digital transitions. A sine or sawtooth signal is not automatically safe: amplitude, voltage limits, edge speed, noise, and frequency must meet the specific clock-input specifications. Oscillator circuits and input-conditioning circuits can turn an analog oscillation into usable clock edges. For this lesson, think of the CPU clock as a repeating digital pulse signal, and always check the MCU datasheet before connecting an external clock source.

### Is there a register-map file like YODA?

**Question:** Is there one file that lists all TM4C123 registers and describes their fields?

**Answer:** The closest common format is **CMSIS-SVD**, an XML description of a device's peripherals, registers, fields, access types, and descriptions. A debugger can use an SVD file to show a readable peripheral-register view. Availability and completeness vary by device and tool.

For this TM4C123, use the [datasheet](./tm4c123gh6pm.pdf) as the authoritative source for register behavior and field descriptions. TI's `tm4c123gh6pm.h` device header provides C names, addresses, and many bit masks, but it is not a full prose register reference. CCS may also provide a **Peripheral Registers** view through its installed device support; this is separate from the CPU core-register view.

To inspect an SVD in a GUI, you can open the XML in VS Code and use its XML outline, or use a debugger's SVD Peripheral Viewer for a register-and-field tree. VS Code's Cortex-Debug ecosystem provides an SVD peripheral viewer, but it is intended to work with a supported GDB debug server and debug session. Since this project already uses CCS and the LaunchPad's ICDI successfully, first check CCS's **Registers/Peripheral Registers** views; no extra tool is needed just to study the map.

### Can I show the base and offset in a register macro?

**Question:** Can I write `base + offset` inside `#define` instead of writing the final address?

**Answer:** Yes. A macro can contain a compile-time address expression. Use unsigned constants and parentheses to make the calculation clear:

```c
#define SYSCTL_BASE       0x400FE000u
#define SYSCTL_RCC_OFFSET 0x060u
#define SYSCTL_RCC_R \
    (*((volatile uint32_t *)(SYSCTL_BASE + SYSCTL_RCC_OFFSET)))
```

The compiler evaluates the address expression when building the program. This produces the same address as `0x400FE060u`, while keeping the base and register offset visible for learning and maintenance.

### How many general-purpose timers are there, and why choose Timer 0?

**Question:** Does the TM4C123GH6PM have five timers? Can we use another one, and why are there several?

**Answer:** It has **six 16/32-bit general-purpose timer modules**, numbered Timer 0 through Timer 5. It also has **six 32/64-bit wide-timer modules**, numbered Wide Timer 0 through Wide Timer 5. Timer 0 is just our first example; you can use another available timer.

Each general-purpose timer module has Timer A and Timer B halves. They can usually work as two separate 16-bit timers or be combined as one 32-bit timer. Each wide-timer module has wider halves: two separate 32-bit timers or one combined 64-bit timer. The exact modes and pin options depend on the timer and its configuration.

Multiple timers let firmware keep independent timing jobs running at once, such as a periodic task and an input-capture measurement. When choosing one in a real project, check that it is not already used by other code and that its required mode or capture/output pins are available. For clock gating, the module number selects the bit: Timer 0 uses bit 0, Timer 1 uses bit 1, and so on.

### Why are Timer 0 and Timer 1 both clocked?

**Observed on this setup:** Bits 0 and 1 were set in both `SYSCTL_RCGCTIMER` and `SYSCTL_PRTIMER`, so Timer 0 and Timer 1 were both clocked and reported ready. The Lesson 12 example requests only Timer 0. Its `|=` operation sets bit 0 while preserving other bits, so Timer 1 may have been enabled by earlier code or another initialization step. In an application, enable only the timer modules you need, and avoid disabling a module another part of the program uses.

### How do I wait until two timer modules are ready?

**Question:** My combined readiness check uses `== 0u`. Does that wait for both Timer 0 and Timer 1?

**Answer:** No. With a combined mask, checking `== 0u` only waits until at least one selected ready bit becomes 1. To wait for *all* selected modules, compare the masked status with the full mask:

```c
#define TIMER0_CLOCK (1u << 0)
#define TIMER1_CLOCK (1u << 1)
#define TIMER_CLOCKS (TIMER0_CLOCK | TIMER1_CLOCK)

SYSCTL_RCGCTIMER_R |= TIMER_CLOCKS;
while ((SYSCTL_PRTIMER_R & TIMER_CLOCKS) != TIMER_CLOCKS)
{
}
```

In the submitted example, the address expressions are fine; adding `u` suffixes to the constants is clearer. The comment should say that bits 0 and 1 are set, not only bit 0. `SYSCTL_RCC_R` is unused in this clock-gating check and can be removed unless you use it elsewhere.

**Updated solution observed:** The readiness loop now compares the masked `PRTIMER` value against `TIMER_CLOCKS`, so it waits for both Timer 0 and Timer 1. The clock request can also use the same named mask:

```c
SYSCTL_RCGCTIMER_R |= TIMER_CLOCKS;
while ((SYSCTL_PRTIMER_R & TIMER_CLOCKS) != TIMER_CLOCKS)
{
}
```

## Your notes

- My prediction: does clock enable start the counter?:
- Did the ready loop finish?:
- What did CCS show for Timer 0 bit 0?:
- What is still unclear?:

## Short check

1. What clock source is selected after a power-on reset if software does not change it?
2. What is the difference between system clock frequency and peripheral clock gating?
3. Which bit enables Timer 0 in `SYSCTL_RCGCTIMER`?
4. Does this lesson's program start Timer 0 counting?

## Exercises

### Exercise 1 — Calculate one clock period

**Goal:** Convert the 16 MHz system clock to a period.

**Solution:**

```text
period = 1 / 16,000,000 seconds = 62.5 ns
```

**Check:** Your answer should be 62.5 nanoseconds per cycle.

### Exercise 2 — Calculate cycles in one millisecond

**Goal:** Estimate how many 16 MHz clock cycles occur in 1 ms.

**Solution:**

```text
16,000,000 cycles/s * 0.001 s = 16,000 cycles
```

**Check:** You should get 16,000 cycles. A later timer lesson will show why the programmed reload value can be one less than the number of cycles.

### Exercise 3 — Enable Timer 1 instead

**Goal:** Enable Timer 1's clock and wait until it is ready.

**Solution:**

```c
#define TIMER1_CLOCK (1u << 1)

SYSCTL_RCGCTIMER_R |= TIMER1_CLOCK;
while ((SYSCTL_PRTIMER_R & TIMER1_CLOCK) == 0u)
{
}
```

**Check:** Bit 1 should be set in both `SYSCTL_RCGCTIMER` and `SYSCTL_PRTIMER`. Timer 1 still will not count.

### Exercise 4 — Enable Timer 0 and Timer 1

**Goal:** Request clocks for two timer modules without changing other bits.

**Solution:**

```c
#define TIMER0_AND_TIMER1_CLOCK ((1u << 0) | (1u << 1))

SYSCTL_RCGCTIMER_R |= TIMER0_AND_TIMER1_CLOCK;
while ((SYSCTL_PRTIMER_R & TIMER0_AND_TIMER1_CLOCK)
       != TIMER0_AND_TIMER1_CLOCK)
{
}
```

**Check:** Bits 0 and 1 should be set in both registers before the loop exits.

### Exercise 5 — Check whether a clock gate starts a timer

**Goal:** Explain what the Lesson 12 code does and does not do.

**Solution:** It enables the Timer 0 module clock and waits for readiness. It does not configure a timer mode, load a period, or set the Timer Enable bit.

**Check:** Find the timer's `GPTMCTL` register in the datasheet. The Lesson 12 code never writes to it, so it has not started the counter.

## Next lesson

Next, we will configure SysTick to create a measured periodic event. We will use the clock rate to calculate its reload value.
