This research brief provides a technical foundation for understanding model compression techniques—specifically quantization and pruning—within the context of edge AI deployment in 2026.

### **Core Content**

#### **1. Numerical Representations: INT8, FP16, and BFloat16**
*   **FP16 (Half Precision):** 
    *   **Structure:** 16 bits (1 sign, 5 exponent, 10 mantissa).
    *   **Mechanism:** Provides a balance between range and precision. It is the standard for most edge inference today.
    *   **Nuance:** Susceptible to overflow/underflow because of its narrow 5-bit exponent (range: $\approx 6 \times 10^{-8}$ to $65,504$).
*   **BFloat16 (Brain Floating Point):**
    *   **Structure:** 16 bits (1 sign, 8 exponent, 7 mantissa).
    *   **Mechanism:** Truncated version of FP32. It maintains the same dynamic range as FP32 but sacrifices precision (fewer mantissa bits). 
    *   **Why it matters:** In 2026, it is the preferred format for "on-device fine-tuning" because it does not require loss scaling (unlike FP16).
*   **INT8 (8-bit Integer):**
    *   **Structure:** 8 bits (fixed point). Range: $[-128, 127]$.
    *   **Mechanism:** Weights are mapped from floating-point to a discrete integer grid using a **Scale** ($S$) and **Zero-point** ($Z$).
    *   **Nuance:** While it reduces memory by 4x vs. FP32, it requires "calibration" to find the optimal clipping range for activations to minimize precision loss.

#### **2. Pruning Paradigms: Structured vs. Unstructured**
*   **Unstructured Pruning (Fine-grained):**
    *   **Mechanism:** Removes individual weights based on a saliency criterion (usually smallest absolute magnitude $|w|$).
    *   **Hardware Impact:** Results in "sparse" matrices with irregular zero patterns. Standard 2026 NPUs (Neural Processing Units) struggle with this because they rely on SIMD (Single Instruction, Multiple Data) or systolic arrays which require contiguous data blocks. Speedup is often $0\times$ unless using specialized sparse kernels.
*   **Structured Pruning (Coarse-grained):**
    *   **Mechanism:** Removes entire filters, channels, or layers.
    *   **Hardware Impact:** Directly reduces the dimensions of the weight tensors (e.g., a $64 \times 64$ conv becomes $32 \times 64$). 
    *   **Trade-off:** Harder to maintain accuracy. Removing an entire filter removes a learned "feature," whereas unstructured pruning only removes "noise."
*   **The 2:4 Semi-Structured Sparsity (NVIDIA/ARM 2026 Standard):**
    *   A hybrid approach where exactly 2 out of every 4 contiguous weights are zeroed. Hardware like NVIDIA Blackwell/Jetson Thor uses "Sparse Tensor Cores" to skip the zero entries, yielding a $2\times$ theoretical (and $\approx 1.2$–$1.5\times$ practical) throughput increase without the memory-access overhead of fully unstructured sparsity.

#### **3. Quantization-Aware Training (QAT)**
*   **The Problem:** Post-Training Quantization (PTQ) often fails for bit-widths below 8 (e.g., INT4) because the "quantization noise" is introduced after the model has converged.
*   **Mechanical Process:**
    *   **Fake Quantization:** During the forward pass, weights and activations are "quantized" to simulate the error, but they are stored as floats to allow small gradient updates.
    *   **Straight-Through Estimator (STE):** Since the rounding function $round(x)$ has a gradient of 0 almost everywhere (making backpropagation impossible), STE approximates the gradient as an identity function: $\frac{\partial Q(x)}{\partial x} \approx 1$.
*   **Result:** The model "learns" to be robust to the rounding errors, often recovering $>99\%$ of FP32 accuracy even at INT4/INT8 levels.

#### **4. Memory Bandwidth and the "Memory Wall"**
*   **Concept:** In edge devices (mobile, robotics), the cost of moving data from DRAM to the NPU is often $100\times$ higher in energy and latency than the actual multiplication.
*   **Weight Sparsity vs. Bandwidth:** Pruning is not just about reducing "math" (FLOPs); it is about reducing the number of weights that must be fetched from memory. 
*   **2026 Context:** Many edge NPUs are "memory-bound." If a model has 50M parameters and the device has 50 GB/s bandwidth, the maximum possible frame rate is limited by how fast those 50M weights can be loaded, regardless of how many Tera-OPS the chip claims.

---

### **Mathematical Content: Quantization worked example**

**Objective:** Map a floating-point weight tensor $W_{fp}$ to an INT8 tensor $W_{q}$ using **Asymmetric Quantization**.

**Formulae:**
1.  **Scale ($S$):** $S = \frac{R_{max} - R_{min}}{Q_{max} - Q_{min}}$
2.  **Zero-point ($Z$):** $Z = round(Q_{min} - \frac{R_{min}}{S})$
3.  **Quantization:** $W_{q} = clamp(round(\frac{W_{fp}}{S} + Z), Q_{min}, Q_{max})$

**Worked Example:**
*   **Input Range ($R$):** $W_{fp}$ spans $[-1.2, 2.8]$.
*   **Target Range ($Q$):** UINT8 $[0, 255]$.
*   **Step 1 (Scale):** $S = \frac{2.8 - (-1.2)}{255 - 0} = \frac{4.0}{255} \approx 0.01568$
*   **Step 2 (Zero-point):** $Z = round(0 - \frac{-1.2}{0.01568}) = round(76.53) = 77$
*   **Step 3 (Quantize a value):** If we have a weight $W = 0.5$:
    $W_{q} = round(\frac{0.5}{0.01568} + 77) = round(31.88 + 77) = round(108.88) = 109$.
*   **Verification (Dequantize):** $W_{approx} = S \times (W_{q} - Z) = 0.01568 \times (109 - 77) = 0.50176$.

---

### **Key Evidence & Data**
*   **Inference Speedup:** NVIDIA reports that **2:4 structured sparsity** on Hopper/Blackwell architectures provides a **1.2x to 1.5x** end-to-end speedup for LLMs and CNNs compared to dense counterparts (HPC-AI, 2025).
*   **Energy Consumption:** Moving data from off-chip DRAM to an NPU consumes $\approx 100\text{--}200$ pJ/bit, while a 32-bit float addition consumes only $\approx 0.1$ pJ (Stanford Research, 2024). This justifies pruning as a power-saving strategy.
*   **Quantization Loss:** PTQ on MobileNet-V2 (a sensitive architecture) typically causes a **$10\text{--}15\%$** drop in Top-1 accuracy when moving to INT8. Using QAT reduces this drop to **$<1\%$** (IBM Research).

---

### **Common Misconceptions**
1.  **"Pruning always speeds up the model":** **Incorrect.** Unstructured pruning creates sparse matrices that often run *slower* on standard hardware due to cache misses and the inability to use vector instructions.
2.  **"Quantization is just for saving memory":** **Incorrect.** While it saves space, the primary goal at the edge is leveraging **Integer Arithmetic Units**, which are significantly faster and more energy-efficient than Floating Point Units (FPUs).
3.  **"INT8 is always 4x smaller than FP32":** **Mostly correct**, but students forget that quantization adds overhead in the form of **Scale and Zero-point metadata** (though negligible at scale).

---

### **Concrete Examples & Applications**
*   **NVIDIA Jetson Thor (2026):** A specialized edge module for humanoid robotics that uses **FP8 (E4M3)** for vision-based obstacle avoidance. It utilizes QAT to maintain precision for depth estimation.
*   **Automotive Safety (ADAS):** Real-time pedestrian detection systems (e.g., Mobileye) use **Structured Pruning** to remove entire "Redundant Feature Maps" in early CNN layers to hit $<10$ms latency requirements.

---

### **Diagram Opportunities**
1.  **Numerical Precision Bit-Strip:** A horizontal bar diagram comparing FP32, FP16, and BF16. It should highlight the "Exponent" and "Mantissa" sections in different colors to show why BF16 has the same *range* as FP32 but less *precision*.
2.  **Sparsity Patterns:** A $4 \times 4$ grid comparison.
    *   Grid A (Unstructured): Randomly scattered 0s.
    *   Grid B (Structured): Entire rows or columns of 0s.
    *   Grid C (2:4 Sparsity): Every block of 4 cells has exactly 2 colored and 2 white cells.
3.  **The QAT Training Loop:** A flow diagram showing: *Standard Weight ($W$)* $\rightarrow$ *Fake Quantization Node* $\rightarrow$ *Quantized Weight ($W_q$)* $\rightarrow$ *Forward Pass* $\rightarrow$ *Loss* $\rightarrow$ *Backward Pass (STE bypasses Quant Node)* $\rightarrow$ *Update original Float Weight ($W$)*.