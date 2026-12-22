# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="1174" alt="image" src="https://github.com/user-attachments/assets/4cadcd3e-6d83-4830-ad1c-1d37ef1b09e1" />
<img width="1600" height="1248" alt="image" src="https://github.com/user-attachments/assets/0cada013-b9eb-4a0b-a4b6-e8b5bf177a03" />

# OUTPUT GRAPH :
<img width="1137" height="1280" alt="image" src="https://github.com/user-attachments/assets/2c6297fc-becb-4d49-98eb-70085ba5d4b1" />

# RESULT :
The FIR filter was designed using Rectangular window.
<img width="1280" height="409" alt="image" src="https://github.com/user-attachments/assets/092e401e-70ac-466b-b9e3-569e5242850d" />

