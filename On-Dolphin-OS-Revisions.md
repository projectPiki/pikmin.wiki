As per `OSInit`:
- Versions `GPIJ01_01`, `GPIJ01_02`, `GPIE01_00`, and `GPIE01_01` use Dolphin OS revision **37**, built Jul 19 2001, 05:43:42.
- Version `DPIJ01_PIKIDEMO` (JPN demo) uses Dolphin OS revision **47**, built Oct 2, 2001 at 11:02:22.
- Version `G98E01_PIKIDEMO` (USA demo) Dolphin OS revision **47**, built Nov 12, 2001, 01:46:17.
- Version `GPIP01_00` (PAL rev 0) and `G98P01_PIKIDEMO` (PAL demo) use Dolphin OS revision **49**, built Dec 17, 2001 18:46:45.

Macros to control the conditional compilation of revisional differences within the Dolphin OS library can be found in the fabricated header "OS/OSVersion.h".  As a general rule, avoid using Pikmin-specific `VERSION_XYZ` macros in Dolphin OS code whenever possible.  This is usually easy as the evolution of Dolphin OS code appears to be linear (at least it was for the slice of versions we are concerned with), and ideally it makes the code more portable to other decompilation projects referencing our work.