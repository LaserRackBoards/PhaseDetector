# PhaseDetector
RF phase detector for creating error-signal between reference and input-signal. Monitor-output for 
input-signal via 10dB coupler. 

* [BUF602](https://www.ti.com/product/BUF602) buffers RF and LO inputs
* [AD8597](https://www.analog.com/en/products/ad8597.html) output amplifier (2, 10, 100 V/V), 10 MHz BW at G=+1
* [LPF-B0R3](https://www.minicircuits.com/pdfs/LPF-B0R3+.pdf) output low-pass filter, -3dB at 460 kHz
* phase detector
    * SYPD-1, 1-100 MHz
    * SYPD-2, 10-200 MHz
    * SYPD-52W, 300-650 MHz

See also:

* [TU-Darmstadt-APQ/PDH-module](https://github.com/TU-Darmstadt-APQ/PDH-module), LT1568 low-pass filter, ADA4898-2 output amplifier (65 MHz BW at G=+1)
* [Pounder](https://github.com/sinara-hw/Pounder/issues/1), ADE-1 mixer, ADA4897 output amp, AD9959 DDS

Used for:

* Fiber Length Stabilization error signal
* MTS (Modulation Transfer Spectroscopy) error signal
* PDH-locking(?) error signal

Use Mini-Circuits SYPD-1, SYPD-2, SYPD-52W depending on frequency.

![pd](phasedetector_pcb.png)
