A script is installed on the system to measure avg current consumption over the span of 30s. It can be ran using `envhub-avg-currents`. The following table shows optimizations stacked on top of each-other as they are implemented.

| Trial | Peripheral (mA) | Compute (mA) | System (mA) |
|---|---|---|---|
| No optimizations | 152.80 | 376.63 | 529.43 |
| LCDC & MCASP0 disabled | 142.33 | 353.40 | 495.73 | 
| Powersave governor and limited max frequency to 300MHz | 142.37 | 308.70 | 451.07 |
| USB, sound, & HDMI controller disabled | 141.77 | 307.30 | 449.07 |