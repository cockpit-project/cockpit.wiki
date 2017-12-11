## Goal

Display a consistent and immediately understandable visualization of memory usage, custom-tailored to how Linux manages memory.

### Sub-goals

1. Display (accurate) total amount of memory
2. Show actively used memory in a clear manner
3. Consider buffers/caches as part of available / free-to-use memory
4. Implement warning/error states, when system is actually out of usable RAM
5. Swap?
   - _Should swap be part of the main memory graph or handled separately? An open question._

## Related issues

### Overview
- [Cockpit's memory usage graphs includes the cache but makes no distinction](https://github.com/cockpit-project/cockpit/issues/2751)
- [How much RAM do I have?](https://github.com/cockpit-project/cockpit/issues/1838)
- [machines: amount of RAM and how it's used is separate](https://github.com/cockpit-project/cockpit/issues/8052)

### Containers
- [Container memory usage](https://github.com/cockpit-project/cockpit/issues/5065)
- [No CPU, Memory Graphs on Kubernetes](https://github.com/cockpit-project/cockpit/issues/3270)
- [Explicitly deal with containers without resource monitoring.](https://github.com/cockpit-project/cockpit/issues/391)
- [Combined memory graph should turn red when the limit is approached.](https://github.com/cockpit-project/cockpit/issues/381)

### Services
- [Resource graphs for all service tabs](https://github.com/cockpit-project/cockpit/issues/846)

### Semi-related
- [No obvious way to get back to System page from the CPU and Memory pages](https://github.com/cockpit-project/cockpit/issues/6060)
- [Switch from KiB/MiB to KB/MB in order to match CLI better?](https://github.com/cockpit-project/cockpit/issues/704)

## Current implementations

Right now, Cockpit has multiple graphs of memory usage and:

- None of the memory graphs are consistent
- Memory graphs are wildly inaccurate, with regard to telling the story of how memory is being used

[**TBD**: Insert screenshots]

## Design

[**TBD**]

## Reference

- "[Linux Ate My RAM](https://www.linuxatemyram.com/)" 