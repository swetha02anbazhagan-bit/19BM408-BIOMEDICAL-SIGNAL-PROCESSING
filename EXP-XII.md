# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1072" height="1280" alt="image" src="https://github.com/user-attachments/assets/4c4c4430-f978-4dd3-a296-68cfdc145d07" />
<img width="1280" height="187" alt="image" src="https://github.com/user-attachments/assets/8c68a4f2-d122-4cde-b8bc-4bdd250d0fd7" />

# OUTPUT GRAPH :
<img width="1599" height="1286" alt="image" src="https://github.com/user-attachments/assets/993e3f08-652a-49c6-9d3c-8040ce6795a3" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.
<img width="1280" height="468" alt="image" src="https://github.com/user-attachments/assets/e09419fd-f277-4718-b274-f9d2fb997735" />

