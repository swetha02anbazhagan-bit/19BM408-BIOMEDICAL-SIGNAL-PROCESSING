# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1014" height="1280" alt="image" src="https://github.com/user-attachments/assets/b0beeb28-7ff1-464a-b6d6-3e437bc43f1f" />
<img width="1599" height="1195" alt="image" src="https://github.com/user-attachments/assets/db35eb1c-6a6c-4160-bae6-bbb06f23ecc2" />

# OUTPUT GRAPH :
<img width="1599" height="1322" alt="image" src="https://github.com/user-attachments/assets/ef664c18-4aff-42af-918f-43b9c910f6d2" />

# RESULT :
The FIR filter was designed using Hamming window .
<img width="1280" height="527" alt="image" src="https://github.com/user-attachments/assets/a3917750-86d2-468d-a4d1-42ad75f62375" />

