# Lesson 11 — How startup code and the linker place code and data

## Today's goal

Understand the difference between:

- The **linker**, which assigns code and data addresses when building the program.
- The **startup code**, which prepares the program's memory after reset.

We will use your existing CCS project. No new firmware is needed.

## Before you begin

You have seen:

- The handler instruction at `0x0000026C`, in Flash.
- The exception stack frame at `0x200001E0`, in SRAM.
- The initial stack pointer symbol `__STACK_TOP` in the startup file.

Predict: Does the linker run on the LaunchPad each time it resets, or does it do its work on your Mac when you build?

## The linker: places things during the build

Your C files are compiled into machine code and data sections. The linker combines them and assigns addresses using the project's linker command file, often a file ending in `.cmd`.

The linker command file describes the memory available to the program and where sections should go. Common sections include:

| Section | Typical contents | Typical location |
|---|---|---|
| `.text` | Instructions, including functions such as `main` and `GPIOPortFIntHandler` | Flash |
| `.const` | Constant data | Usually Flash |
| `.data` | Initialized writable global or static variables | SRAM at run time; initial values are kept in Flash |
| `.bss` | Zero-initialized or uninitialized global and static variables | SRAM |
| Stack | Function calls, local storage when needed, and exception frames | SRAM |

These are common arrangements, not a rule for every program. The linker command file decides the actual placement. Local variables may be kept in CPU registers instead of SRAM.

For example:

```c
uint32_t setting = 7u;       // Initial value is stored in the program image.
volatile uint32_t count;     // Starts at zero; runtime variable is in SRAM.
```

At run time, `setting` is writable in SRAM. The initial value `7` must also be available in Flash so startup code can initialize it. `count` is typically placed in `.bss` and set to zero during startup.

The linker does not run on the LaunchPad. It runs on your computer during the build and produces the executable image and, when enabled, a `.map` report.

## Startup code: prepares memory after reset

The linker places the pieces, but the Cortex-M still needs a starting point. The vector table provides it:

1. The first vector-table word gives the initial stack pointer value.
2. The second word gives the reset-handler address.
3. The processor loads the stack pointer and starts the reset handler.
4. CCS startup code branches into the C runtime, commonly `_c_int00`.
5. The C runtime copies initialized data into SRAM and zeros the `.bss` section.
6. It then calls `main`.

This explains why a global variable can start at zero even though SRAM is not Flash: startup code initializes it before `main` runs.

The stack is placed in SRAM. The startup file uses the linker-provided `__STACK_TOP` symbol for the first vector-table entry.

### What does `ResetISR` do?

The startup file contains:

```c
void ResetISR(void)
{
    __asm("    .global _c_int00\n"
          "    b.w     _c_int00");
}
```

After reset, the Cortex-M loads the initial stack pointer from vector-table entry 0 and begins at the reset handler address in entry 1. In this startup file, that handler is `ResetISR`.

- `.global _c_int00` makes the `_c_int00` symbol visible to the assembler/linker. The CCS C runtime provides the actual routine.
- `b.w _c_int00` branches to that routine. It is a branch, not a C function call; it does not create an ordinary function return address in `LR`.
- The C runtime performs C program initialization, including preparing initialized data and zero-initialized data, then calls `main`. The startup comment also says this routine enables the floating-point unit.

So `ResetISR` is a small bridge: hardware reset enters the startup handler, and the handler transfers control to the C runtime. The linker resolves `_c_int00` when building the program; the LaunchPad executes it after reset.

### How much startup and linker detail should I learn now?

**Question:** As a beginner, am I expected to master the linker and reset-handler details?

**Answer:** No. For now, understand the basic roles:

- The linker assigns addresses and places sections during the build.
- The vector table gives the initial stack pointer and reset-handler address.
- Startup code passes control to the C runtime.
- The C runtime prepares C variables and calls `main`.

You do not need to memorize linker syntax or write your own startup code. Go deeper when you need to debug a reset problem, inspect variable placement, understand a linker error, build a bootloader, or customize startup behavior. For now, be able to find the `.cmd` and startup files and explain their jobs in simple terms.

## Connect it to your addresses

```text
0x0000026C   handler instruction -> Flash
0x200001E0   saved exception frame -> SRAM
0x400FE608   SYSCTL_RCGCGPIO -> peripheral register
```

The linker places the handler in Flash and reserves SRAM for runtime data and stack. The peripheral address is defined by the chip's hardware memory map, not chosen for your C variable.

## CCS steps

1. In **Project Explorer**, expand your project and find the linker command file ending in `.cmd`. It may be named for the device.
2. Open it and look for the `MEMORY` and `SECTIONS` commands. `MEMORY` describes regions; `SECTIONS` places program sections into them.
3. Open the startup C file. Search for `g_pfnVectors`, `__STACK_TOP`, `ResetISR`, and `_c_int00`.
4. Build the project. If CCS produces a `.map` file in the build output folder, open it and search for `.text`, `.data`, `.bss`, and the stack symbol.
5. In a halted debug session, inspect `&main_count` in **Watch**. Its address should be in SRAM.

The file names and exact linker syntax can differ between CCS projects. Do not edit the `.cmd` file in this lesson; just identify what it describes.

## The simple model

- **Linker:** decides where code and data will live when you build.
- **Startup code:** runs after reset and prepares runtime memory before `main`.
- **Flash:** commonly stores instructions and initial data values.
- **SRAM:** holds writable runtime variables and the stack.

For now, focus on recognizing these jobs. You do not need to modify a linker command file.

## Questions we discussed

### Where does the linker run?

**Question:** Does the linker run on the LaunchPad at reset, or on the Mac during the build?

**Prediction and answer:** The linker runs on the Mac during the build. It combines compiled files and assigns addresses to code and data sections. The LaunchPad runs the linked program; its startup code prepares memory after reset.

### What does my linker command file place in Flash and SRAM?

**Observed in this CCS project:** `FLASH` starts at `0x00000000` with length `0x00040000` (256 KiB), and `SRAM` starts at `0x20000000` with length `0x00008000` (32 KiB). `.intvecs`, `.text`, `.const`, `.cinit`, `.pinit`, and `.init_array` are placed in Flash. `.data`, `.bss`, `.sysmem`, and `.stack` are placed in SRAM. The file also defines `__STACK_TOP = __stack + 512`.

## Your notes

- My prediction about when the linker runs:
- Name of my linker command file:
- Where did CCS place `.text`?:
- Where did CCS place `main_count`?:
- What is still unclear?:

## Short check

1. Does the linker run on the LaunchPad at reset?
2. What does the first word of the vector table provide?
3. What does startup code do to `.bss`?
4. Where does the stack live on this TM4C123?

## Exercises

### Exercise 1 — Identify build-time and run-time work

**Goal:** Tell what the linker does and what startup code does.

**Solution:**

```text
Linker: assigns addresses and places sections during the build.
Startup code: prepares runtime memory after reset and calls main.
```

**Check:** Explain why the linker does not need to run every time the board is reset.

### Exercise 2 — Classify program sections

**Goal:** Predict typical locations for code and writable data.

**Solution:**

```text
Function instructions (.text): Flash
Initialized writable global (.data): SRAM at run time, with initial value in Flash
Zero-initialized global (.bss): SRAM, zeroed by startup
Stack and exception frame: SRAM
```

**Check:** Compare these expectations with the `.cmd` file or `.map` report in your CCS project.

### Exercise 3 — Follow the reset vector

**Goal:** Identify how the CPU begins execution after reset.

**Solution:** In the startup file's vector table, the first entry is the initial stack pointer (`__STACK_TOP`) and the second entry is `ResetISR`.

**Check:** Find both entries in the startup file and explain their different jobs.

### Exercise 4 — Find `main_count` in SRAM

**Goal:** Verify where a writable global variable is placed.

**Solution:** In CCS Watch, evaluate:

```c
&main_count
```

**Check:** The address should be within the TM4C123 SRAM range `0x20000000`–`0x20007FFF`.

### Exercise 5 — Explain why `count` starts at zero

**Goal:** Connect a C variable to the `.bss` startup step.

**Solution:** A file-scope variable with no explicit initializer, such as `volatile uint32_t count;`, is zero-initialized by C. The startup runtime clears its `.bss` storage before calling `main`.

**Check:** Set a breakpoint at the beginning of `main` and inspect `count`; it should be zero before your code increments it.

## Next lesson

Next, we will cover the system clock and peripheral clock gating. Those are the minimum foundations needed to calculate SysTick and timer periods.
