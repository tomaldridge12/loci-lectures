**Core Content**

**1. Emergency Field Repairs**
*   **Tire Booting:** A "boot" is a structural patch used to reinforce a tire casing when a cut or "slash" is too large for a tube to contain (usually >3mm). Mechanically, the boot prevents the high-pressure inner tube from herniating through the tire wall, which would cause an immediate second blowout. 
    *   *Technique:* Clean the internal casing; insert a non-stretchable material (specialized adhesive boots like Park Tool TB-2, or improvised Tyvek/denier plastic) between the tube and the tire. 
    *   *Nuance:* In emergencies, a currency note (e.g., a £5 note or $1 bill) works because the paper is infused with polymer fibers that resist tensile stress.
*   **Vulcanizing Tube Patches:** Unlike a standard "sticker" patch, chemical vulcanization uses a solvent (polyisoprene) to dissolve the top layer of the butyl rubber tube. The "glue" is actually a catalyst that fuses the patch and tube into a single continuous piece of rubber.
    *   *Crucial Step:* The fluid must "flash off" (evaporate) for 2-3 minutes until matte before applying the patch. Applying while wet prevents the chemical bond.
*   **Chain Bypassing:** When a rear derailleur or a specific link fails, the "chain breaker" tool is used to drive out a rivet. To bypass a broken derailleur (converting to a temporary single-speed), the chain is shortened and routed directly from a front chainring to a single rear cog.
    *   *Mechanical Constraint:* The "Straight Chainline" rule—the chain must be perfectly vertical between the chosen ring and cog to prevent the chain from "walking" off the teeth under torque.

**2. Physics of Load Mechanics**
*   **Center of Gravity (CoG):** The theoretical point where the combined mass of the bike and rider is concentrated. Loading weight high (e.g., on top of a rear rack) raises the CoG, increasing the "tipping lever" and making the bike unstable during cornering. 
*   **Torque Distribution ($T = F \times d$):** Panniers acting on the front fork create a "steering moment." 
    *   *Front Loading:* Low-rider racks place weight close to the steering axis (low $d$). High-mounted handlebar bags increase the distance ($d$) from the pivot, requiring more force to correct steering deviations.
    *   *Yaw and "Wag":* Excessive rear-heavy loading (beyond a 60/40 rear-to-front ratio) decreases the "normal force" on the front tire, leading to "speed wobble" or "shimmy"—a self-sustaining oscillation of the frame (Wilson & Papadoupolos, 2004).

**3. Advanced Diagnostics: BB and Headset**
*   **Headset Play:** Mechanical looseness in the bearings connecting the fork to the frame. 
    *   *Diagnosis:* Engagement of the front brake while rocking the bike fore/aft. Feeling a "clunk" at the upper or lower bearing race indicates play.
    *   *Adjustment:* On threadless systems, the stem "pinch bolts" must be loosened *before* the top cap (compression bolt) is tightened. The top cap acts as a pre-load mechanism, not a structural fastener.
*   **Bottom Bracket (BB) Play:** Lateral movement in the crank spindle. 
    *   *Portable Torque Tools:* Use of "preset" torque keys (e.g., 5Nm) is critical. Over-tightening BB components can crush bearing retainers; under-tightening leads to "fretting," where the hardened steel spindle micro-abrades the softer aluminum crank arm.

**4. Repair Kit Synthesis & Failure Probability**
*   **Priority 1: High Probability / High Field-Repairability.** (Tires/Tubes). 40-50% of all mechanical failures.
*   **Priority 2: Moderate Probability / Critical Impact.** (Broken Spokes, Chain Links). Requires specific tools (Spoke key, Chain tool).
*   **Priority 3: Low Probability / Terminal Impact.** (Broken Derailleur Hanger). This is a "sacrificial" aluminum piece designed to snap to save the frame. A spare hanger is 15g but saves the entire trip.
*   **The "Multi-use" Metric:** Tools are prioritized by "Functions per Gram." A 5mm hex key is high-value as it adjusts brakes, racks, and derailleurs.

**Key Evidence & Data**
*   **Torque Thresholds:** Most M5 cockpit bolts (stem/bars) have a torque limit of **5–6 Newton-meters (Nm)**. Exceeding this by just 2Nm can cause catastrophic carbon fiber failure (Park Tool, 2023).
*   **Friction and Heat:** During long descents with heavy loads, rim temperatures can exceed **150°C**, potentially melting the adhesive on a tube patch or causing a "heat blowout."
*   **Chain Wear Limit:** A chain is "stretched" (actually pin wear) when a 12-inch span measures **12 1/16 inches** (0.5% wear). At **12 1/8 inches** (1% wear), the chain will begin destroying the cassette teeth (Rohloff AG).

**Common Misconceptions**
*   **Misconception:** "Tightening the headset top cap as hard as possible makes the steering safer." 
    *   *Correction:* The top cap only sets bearing pre-load. Over-tightening "pits" the bearings (indentations), causing "indexed steering" where the bike resists small balancing movements.
*   **Misconception:** "Patching a tube is a temporary fix; you must replace it ASAP." 
    *   *Correction:* A properly vulcanized patch is a permanent molecular bond and is often stronger than the surrounding tube material.
*   **Misconception:** "Put all your heavy gear in the rear panniers because it's easier to pedal."
    *   *Correction:* Placing 10-15% of the load on the front (low-rider racks) actually improves handling by damping road vibrations and balancing the bike's "pitch" center.

**Concrete Examples & Applications**
*   **The Great Divide Mountain Bike Route (GDMBR):** Cyclists on this 2,700-mile trail often use "Frame Bags" (triangular bags inside the frame) specifically to keep the heaviest items (water, tools) at the lowest possible point and centered between the wheels to minimize the *Moment of Inertia*.
*   **The "Dollar Bill" Save:** A documented case in the *Adventure Cycling Association* archives describes a rider using a Tyvek shipping envelope to boot a 2-inch sidewall gash in the Andes Mountains, allowing a 50km descent to the nearest town.

**Mathematical & Quantitative Content**
*   **Center of Mass (1D Calculation):** To find the horizontal Center of Mass ($x_{cm}$) of a loaded bike:
    $$x_{cm} = \frac{(m_{bike} \times x_1) + (m_{front\_load} \times x_2) + (m_{rear\_load} \times x_3)}{M_{total}}$$
    *   *Variables:* $m$ = mass (kg); $x$ = distance from the front axle (m).
*   **Worked Example:** 
    *   Bike mass ($m_1$): 12kg at 0.5m from front axle.
    *   Front Load ($m_2$): 4kg at 0.05m from front axle.
    *   Rear Load ($m_3$): 10kg at 1.0m from front axle.
    *   Total Mass ($M$): 26kg.
    *   Step 1: $(12 \times 0.5) + (4 \times 0.05) + (10 \times 1.0) = 6 + 0.2 + 10 = 16.2$
    *   Step 2: $16.2 / 26 = 0.623m$
    *   *Result:* The CoG is 62.3cm behind the front axle. If the wheelbase is 100cm, this shows a rear-biased weight distribution (~62%), which is acceptable for touring but approaching the "wag" threshold.

**Diagram Opportunities**
1.  **The Vulcanization Process:** A three-panel microscopic view: (1) Roughened butyl rubber with "valleys" for the fluid. (2) Chemical fluid "melting" the top polymer chains. (3) The patch applied, showing the polymer chains of the patch and tube interlocking as they dry.
2.  **Torque Arm and Steering Moment:** A top-down view of a bicycle handlebar. Arrows showing the force ($F$) of a heavy bag swaying side-to-side. A red line showing the distance ($d$) from the steering axis (the stem). Labeling how increasing $d$ (using a handlebar rack) increases the "Turning Moment" ($T$) compared to a low-rider fork rack.
3.  **Headset Compression Stack:** A "exploded" vertical diagram of a threadless headset: Top Cap $\rightarrow$ Compression Bolt $\rightarrow$ Stem $\rightarrow$ Spacers $\rightarrow$ Compression Ring $\rightarrow$ Bearing $\rightarrow$ Headtube. Annotate with "Gap" (3mm space between the top of the steerer tube and the top of the stem) to show why the top cap is able to pull the fork upward to tension the bearings.