## Research Brief: Mobile-First Architectures & Neural Architecture Search (NAS)

### Core Content

#### 1. Inverted Residual Blocks (IRB) & Linear Bottlenecks
The Inverted Residual Block (introduced in **MobileNetV2**, 2018) is the fundamental building block of modern mobile-first CNNs. It reverses the traditional "bottleneck" structure seen in ResNet.
*   **Mechanical Design:**
    *   **Expansion Phase:** A $1 \times 1$ pointwise convolution expands the input channel count by an expansion factor $t$ (typically $t=6$). This projects the feature map into a high-dimensional space.
    *   **Depthwise Convolution:** A $3 \times 3$ depthwise convolution processes the expanded features. By operating on a per-channel basis, it captures spatial information with significantly fewer parameters than standard convolutions.
    *   **Projection Phase (Linear Bottleneck):** A second $1 \times 1$ pointwise convolution projects the high-dimensional features back to a lower dimension. Crucially, the final activation function is **Linear**, not ReLU. 
*   **Why It Matters:** Neural networks process information on "manifolds." Applying non-linearities like ReLU in low-dimensional spaces (bottlenecks) inevitably destroys information. By expanding first, applying the non-linearity in high-dimensional space, and then projecting back linearly, IRBs preserve information more effectively (Sandler et al., 2018).
*   **Edge Case:** Residual skip connections are only used when input and output dimensions match (stride = 1). If stride = 2 (downsampling), the skip connection is omitted to avoid dimension mismatch.

#### 2. Squeeze-and-Excitation (SE) Modules
SE modules provide a "channel-wise attention" mechanism to recalibrate feature maps.
*   **Mechanical Design:**
    *   **Squeeze:** Global Average Pooling (GAP) reduces an $H \times W \times C$ feature map to a $1 \times 1 \times C$ vector, capturing global spatial context for each channel.
    *   **Excitation:** Two Fully Connected (FC) layers with a reduction ratio $r$ (e.g., $r=16$) create a bottleneck. The first FC reduces channels ($C/r$) with a ReLU; the second restores them ($C$) with a Sigmoid gating function.
    *   **Scale:** The resulting $1 \times 1 \times C$ weights are multiplied channel-wise against the original feature map.
*   **Why It Matters:** Standard convolutions treat all channels equally. SE allows the network to "attend" to more informative channels while suppressing noise. In **MobileNetV3**, SE modules are integrated into the IRB after the depthwise convolution, using "Hard-Sigmoid" ($min(max(x+3,0),6)/6$) to save computation on edge hardware (Howard et al., 2019).

#### 3. ShuffleNet: Group Convolutions & Channel Shuffling
ShuffleNet targets the bottleneck of $1 \times 1$ pointwise convolutions, which often account for 90% of the computational overhead in mobile models.
*   **Mechanism:**
    *   **Pointwise Group Convolutions:** Instead of a dense $1 \times 1$ convolution, channels are divided into $G$ groups. Each group is processed independently, reducing complexity by a factor of $G$.
    *   **Channel Shuffle:** Because group convolutions prevent information flow between groups, "shuffling" is performed. It reshapes the $G \times N$ channel tensor into $(N, G)$, transposes it, and flattens it back. This ensures the next layer's groups receive input from all previous groups.
*   **ShuffleNetV2 Improvements (2018):** Research showed that FLOPs are a poor proxy for latency. ShuffleNetV2 introduced four guidelines: (G1) Equal channel width minimizes memory access cost (MAC); (G2) Excessive group convolution increases MAC; (G3) Network fragmentation reduces parallelism; (G4) Element-wise ops (ReLU, Add) are non-negligible. V2 uses a **Channel Split** instead of pure group convolutions to maintain efficiency (Ma et al., 2018).

#### 4. Neural Architecture Search (NAS)
NAS automates the design of architectures by searching for the optimal configuration under hardware constraints.
*   **Principles:**
    *   **Search Space:** The set of possible operations (e.g., $3 \times 3$ conv, $5 \times 5$ IRB, SE on/off).
    *   **Search Strategy:** Algorithms like Reinforcement Learning (RNN controller) or Evolutionary Search.
    *   **Performance Estimation:** In **Hardware-Aware NAS (MNasNet)**, the reward function is $Accuracy \times (Latency / TargetLatency)^\beta$. Latency is measured directly on the target hardware (e.g., Pixel 4, Edge TPU) rather than estimated via FLOPs.
*   **Manual vs. NAS:** Hand-designed models (MobileNetV2) are intuitive but often sub-optimal. NAS-derived models (MobileNetV3, EfficientNet) use varying kernel sizes and expansion factors across layers. **MobileNetV3-Large** achieves higher accuracy than MobileNetV2 while being 20% faster on mobile CPUs (Howard et al., 2019).

---

### Key Evidence & Data
*   **Latency vs. FLOPs:** MobileNetV2 and NASNet have similar FLOPs (~570M), but NASNet latency is 60% higher (183ms vs 113ms) on the same hardware due to higher memory access costs and fragmentation (Tan et al., 2019).
*   **SE Module Impact:** Integrating SE blocks into ResNet-50 increases parameters by only ~10% but achieves accuracy comparable to a ResNet-101 (which has 2x the FLOPs) (Hu et al., 2018).
*   **2026 Edge Hardware Context:** Modern NPUs (Neural Processing Units) on chips like the Snapdragon 8 Gen 5 deliver >100 TOPS but remain limited by memory bandwidth (~80 GB/s), making models with high MAC (Memory Access Cost) like dense group convolutions inefficient regardless of low FLOP counts.

---

### Common Misconceptions
*   **Misconception:** Lower FLOPs always mean faster inference.
    *   **Correction:** Latency is heavily influenced by Memory Access Cost (MAC) and data movement. A model with more FLOPs but a simpler, more parallelizable structure (e.g., standard conv vs. highly fragmented group conv) often runs faster on modern NPUs.
*   **Misconception:** Channel Shuffle is a "free" operation because it has 0 FLOPs.
    *   **Correction:** Channel shuffle requires memory reshaping and transposing. While it consumes no floating-point arithmetic, it incurs significant memory latency and can be a bottleneck on hardware with poor cache management.
*   **Misconception:** NAS designs models from scratch without human input.
    *   **Correction:** Humans still design the "Super-Network" or search space. NAS merely picks the best combination of human-defined blocks (like IRBs).

---

### Concrete Examples & Applications
*   **Smartphones (MobileNetV3):** Real-time background blur in video calls (e.g., Zoom/Google Meet mobile apps) uses MobileNetV3 backbones to process 30fps under a 5W thermal envelope.
*   **Drones (ShuffleNet):** The **DJI Mini** series utilizes ShuffleNet-based architectures for obstacle avoidance. The group convolution approach allows the onboard low-power processor to handle high-resolution image streams without draining the flight battery.
*   **Industrial IoT (Edge TPU):** Manufacturers use **Coral Edge TPUs** running quantized EfficientNet-Lite models for real-time defect detection on assembly lines, where latency must be $<10ms$ per part.

---

### Mathematical Content
**FLOPs Calculation for an Inverted Residual Block**
For an input feature map of size $H \times W \times C$, expansion factor $t$, kernel size $K$, and output channels $C_{out}$:
1.  **Expansion ($1 \times 1$ conv):** $H \times W \times C \times (t \cdot C)$
2.  **Depthwise Conv ($K \times K$):** $H \times W \times (t \cdot C) \times K^2$
3.  **Projection ($1 \times 1$ conv):** $H \times W \times (t \cdot C) \times C_{out}$

**Numerical Example:**
*   Input: $112 \times 112 \times 32$
*   Block: IRB with $t=6$, $K=3$, $C_{out}=16$, Stride=1.
    1.  Expansion: $112^2 \times 32 \times (6 \times 32) = 112^2 \times 32 \times 192 \approx 77.0$ MFLOPs.
    2.  Depthwise: $112^2 \times 192 \times 3^2 \approx 21.6$ MFLOPs.
    3.  Projection: $112^2 \times 192 \times 16 \approx 38.5$ MFLOPs.
    *   **Total:** $\approx 137.1$ MFLOPs.

---

### Diagram Opportunities
1.  **Standard vs. Inverted Residual Block Comparison:** A side-by-side flow diagram. The left shows a standard Residual block (Wide $C \rightarrow$ Narrow $C/4 \rightarrow$ Wide $C$ with skip connection). The right shows an Inverted Residual block (Narrow $C \rightarrow$ Wide $t \cdot C$ [Expansion] $\rightarrow$ Narrow $C_{out}$ [Projection] with skip connection between the narrow bottlenecks).
2.  **Channel Shuffle Mechanics:** A matrix-style diagram showing 3 groups of 3 channels (A1-A3, B1-B3, C1-C3). Stage 1 shows them grouped. Stage 2 shows them reshaped into a $3 \times 3$ grid and transposed. Stage 3 shows the output sequence (A1, B1, C1, A2, B2, C2, A3, B3, C3), highlighting how information from Group A is now mixed into every group for the next layer.
3.  **SE Module Integration:** A block diagram of an IRB. After the "Depthwise Conv" block, insert a sub-branch for the "Squeeze" (GAP icon) and "Excite" (two FC icons). Show the output of this branch re-entering the main pipeline via a "Channel-wise Multiplication" symbol before the "Linear Projection" block.