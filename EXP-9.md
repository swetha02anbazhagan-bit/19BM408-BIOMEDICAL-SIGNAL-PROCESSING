# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1492" height="1600" alt="image" src="https://github.com/user-attachments/assets/54b284b5-9ca1-443e-a6a2-794012d75ba5" />
<img width="1599" height="1254" alt="image" src="https://github.com/user-attachments/assets/d75eaa02-e083-4974-81a7-d16bcbcd46ef" />

# OUTPUT GRAPH :
<img width="1599" height="1261" alt="image" src="https://github.com/user-attachments/assets/6fecae00-7358-4311-8b5f-e8a6b957a644" />

# RESULT :
The FIR filter was designed using Hanning window.
<img width="1280" height="411" alt="image" src="https://github.com/user-attachments/assets/1ef41b69-8ae9-462f-96d3-916c1613831e" />
