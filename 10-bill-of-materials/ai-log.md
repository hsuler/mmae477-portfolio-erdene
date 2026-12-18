# AI log — bill of materials

**Partners:** Huslen Erdene  **AI tool(s) used:** Gemini

One row for each AI suggestion that mattered to a decision, including the ones
you rejected. Catching an AI mistake is a good result: log it.

|#|Part|What the AI suggested or claimed|How we checked it|Source (link)|Kept / rejected, and why|
|-|-|-|-|-|-|
|1|Generating Component Links|In early sizing iterations the AI generated generic Amazon search query URLs instead of live single-product listings|Went through every single one of the links and found the actual product.|https://pyrodrone.com/products/emax-eco-ii-2207-stator-motor-for-5-propeller-racing-and-freestyle-craft-2400kv.|Rejected since it did not meet the project guidelines of having the actual product linked.|
|2|3D-Printed Carbon Fiber Filament (PA6-CF / PETG-CF)|The AI initially suggested a 1750KV motor (sized for 6S voltage) on a 4S (14.8V) battery with a conservative 1150 gf max thrust assumption. \| Checked the propulsion chain equations from the Electric Motors lecture slides: 1750KV on 4S under-spins a 5-inch prop, whereas 2400KV is the proper 4S motor spec, delivering 1490 gf max thrust at 41A with a 5x4x3 prop||||

\# AI log — bill of materials



\*\*Partners:\*\* Huslen Erdene \& Partner  \*\*AI tool(s) used:\*\* Google Gemini



One row for each AI suggestion that mattered to a decision, including the ones

you rejected. Catching an AI mistake is a good result: log it.



|| 4 | 3D-Printed Carbon Fiber Filament (PA6-CF / PETG-CF) for Arms | We asked the AI if we could 3D-print the frame and arms from carbon-fiber filament instead of machining 6061 aluminum ($15 \\times 2\\text{ mm}$) or buying DragonPlate CF tubes. The AI warned that chopped-fiber filament has $E \\approx 4.5\\text{–}7\\text{ GPa}$ (vs. 68.9 GPa for Al) and would deflect 16 mm at hover if kept at 2 mm thickness, recommending thickening the arms to $\\ge 6\\text{ mm}$ and using PA6-CF (nylon-carbon) over PLA-CF for motor heat resistance. | Verified Euler-Bernoulli deflection ($\\delta = PL^3 / 3EI$) showing that increasing arm thickness from 2 mm to 6 mm increases $I$ by $27\\times$ ($10\\text{ mm}^4 \\to 270\\text{ mm}^4$), cutting hover deflection to 0.60 mm. Checked Bambu PAHT-CF (PA6-CF) datasheet for heat deflection and stiffness. | https://us.store.bambulab.com/products/paht-cf | \*\*Kept\*\* AI's recommendation: switched filament in `bom.csv` from generic PETG to a 1 kg spool of PA6-CF ($47.99) and thickened the printed arm geometry so we can print the frame in the Idea Shop. |

| 5 | Flight Controller Comparison (SpeedyBee F405 V5 Stack vs. TBS Lucid H7 FC) | Asked the AI to evaluate our SpeedyBee F405 V5 stack against an H7 controller (TBS Lucid H7 and Holybro Kakute H7 V1.5) against the official ArduPilot/PX4 hardware lists. | Verified directly on `ardupilot.org/copter/docs/common-autopilots.html` that both `SpeedyBee F4 V5` and `TBS LUCID H7` have official ArduPilot firmware targets. Checked pricing and noted that TBS Lucid H7 ($59.95-$73.99) is FC-only and requires a separate 55A ESC (\~$65-$85), whereas SpeedyBee F405 V5 ($126.05) bundles both FC and 55A 4-in-1 ESC. | https://ardupilot.org/copter/docs/common-autopilots.html | \*\*Kept\*\* the SpeedyBee F405 V5 55A Stack for our final BOM to stay well under the $500 budget with plug-and-play JST-SH sockets, while logging TBS Lucid H7 and Kakute H7 in `controller-comparison.csv`. |

| 6 | Battery Continuous Current Limit vs. Full-Throttle Draw | During the 5-step propulsion check, the AI flagged that 4 motors pulling 41A at 100% static bench throttle equals 164A total, which slightly exceeds the XILO 1500mAh 100C battery's 150A continuous rating (1.5Ah × 100C = 150A), though it is well below its 200C (300A) burst rating. | Checked the XILO 1500mAh 4S 100C datasheet and lecture slide 32 propulsion chain formulas ($I\_{\\text{batt,max}} \\ge 4 I\_{\\text{max}}$). | https://www.getfpv.com/xilo-1500mah-4s-100c-basher-lipo-battery-xt60.html | \*\*Kept\*\* the XILO 1500mAh 4S 100C battery for now and explicitly documented this 164A vs. 150A margin miss and mitigation (85% throttle cap or CNHL 130C / 1800mAh 100C swap) in `reflection.md`. |

