FFT real-time spectrum of I/Q data coming as UDP packets of int32 interleaved samples, on port 7373.

Build with:\
meson build\
cd build\
ninja

Options:\
-r \<dB\>  Reference level, i.e. the level at the top of the plot (default 0)\
-d \<dB\>  dB per vertical division, 15 divisions in total (default 10)\
-s \<Hz\>  Sampling frequency, used for the frequency labels at fs/10 per division with 0 Hz in the middle (default: labels relative to fs)\
-m  Start in peak marker mode (marker modes can also be cycled with the m key)

Example:\
./fft-client -r 0 -d 10 -s 2.4e6

Keys:\
space  Save the current spectrum as spectrum.png\
m  Cycle marker mode: off, peak, mouse, peak (avg), mouse (avg). The marker sits on the main (non-averaged) spectrum, or on the average trace in the (avg) modes, with its frequency and level shown at the top. In peak mode it follows the highest point of the spectrum; in mouse mode it follows the mouse pointer while hovering over the window, and stays at the last position when the pointer leaves\
f  Fix the active marker as a reference marker (cyan), at its current frequency and level. The active marker keeps moving as a second marker, and the delta frequency and level from the reference to it are shown. Press f again to remove the reference marker
