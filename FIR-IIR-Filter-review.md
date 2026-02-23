## **Comparison: FIR vs. IIR Filters**

<img width="686" height="620" alt="image" src="https://github.com/user-attachments/assets/1f77af89-5508-4da7-929b-3c8170a879f6" />

## **Key Insights**
* **Linear Phase Importance:** Linear phase is a unique property of FIR filters that ensures all frequencies are delayed by the same amount.
* **Poles and Zeros:** Feed-forward paths (FIR) result in zeros (where gain is driven to zero), while feedback paths (IIR) result in poles (where gain is boosted toward infinity).
* **The Biquad:** The second-order IIR "Biquad" is the industry standard for equalizers and digital synthesis because it is versatile and efficient.
*** Human Hearing:** While IIR filters cause phase distortion, the human ear is generally insensitive to these phase changes in most audio signals, though it is a problem for control signals.
