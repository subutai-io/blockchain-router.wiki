# A. The Design Process (Schematic Design + Component Footprint Libraries):  
1. Power Design  
1.1- Zynq IO Bank Voltages  
_**DONE**_, power-up sequencing has been done    
1.2- All IC Voltages including DDR SODIMMS, MAC PHYs, USB 2 PHY, WIFI+BT4.0, eMMCs and so on  
The USB 5V will be added on 26.11.2017 (Issue [43](https://github.com/subutai-io/subutai-router/issues/43))
All other voltages have been added in the power circuit design   
1.3 PS SODIMM   
_**DONE**_  
1.4 PL SODIMM  
This part has been added to the design but the PL pins couldn't be decided as it should be decided looking at a Vivado design pl DDR controller generation (Issue [22](https://github.com/subutai-io/subutai-router/issues/22)-> DONE)   
_**DONE**_   
1.5 MAC-1 (RGMII) interface for Zynq PS  
_**DONE**_   
1.6 MAC-2 (RGMII) interface for Switch  
_**DONE**_   
1.7 USB UART (debug) interface for Zynq PS  
_**DONE**_    
1.8 USB-2 interface for Zynq PS  
_**DONE**_    
1.9 USB-3 interface for Zynq PS  
_**DONE**_    
1.10 SATA interface for Zynq PS  
_**DONE**_   
1.11 WIFI and BT4.0 interface for Zynq (Wifi to PS sdio, BT4.0 to PL)  
_**DONE**_   
1.12 Clock Synthesizer for GTR  
Will be added on 26.11.2017 (Issue [39](https://github.com/subutai-io/subutai-router/issues/39))   
_**DONE**_   
1.13 JTAG interface for QSPI 
_**DONE**_   
1.14 Boot microSD interface for Zynq PS SDIO  
Will be added on 26.11.2017 (Issue [42](https://github.com/subutai-io/subutai-router/issues/42))   
_**DONE**_   
1.15 PL eMMC array interface  
_**DONE**_   
1.16 TPM interface for PL  
_**DONE**_   
1.17 Arduino, PMOD and Raspberry Expansion interfaces
Raspberry expansion connector will be added on 26.11.2017 (Issue [4](https://github.com/subutai-io/subutai-router/issues/4))   
_**DONE**_   

# B. Layout of PCB   (Issue [23](https://github.com/subutai-io/subutai-router/issues/23))
The layout of components has been done with %70 percentage. The layout is expected to be finished after the clock synthesizer, USB3 connector and i2c expander and i2c multiplexer IC's which are used for clock synth circuit and peripheral reset pins. This layout is expected to be finished on 28.11.2017
# C. Routing of PCB   (Issue [24](https://github.com/subutai-io/subutai-router/issues/24))
The routing is started for the finished layout components but the PL sodimm io pins haven't been decided yet and so it is very important to decide the routing strategy as well as the stack up plan of the PCB. So, the routing is now paused and it will be a cascaded process of the layout of components. The routing process will restart after 28.11.2017 and it will be finished on 22nd of December at "worst case". In the optimistic case which includes we find the PL SODIMM pins for PL DDR controller, it is planned to be finished in 15th December 2017.  **The blocker or retarder issue deviating us from expected schedule is, Ultrazed Evaluation kit which comes with the Vivado 2017 Ultrascale Edition, which will give the pinout of the PL DDR controller.**
1. The Routing - Analysis - will be started 28.11.2017 (Issue [24](https://github.com/subutai-io/subutai-router/issues/24))
1. The Routing - Implementation - will be started 28.11.2017   (Issue [26](https://github.com/subutai-io/subutai-router/issues/26))
1. PCB Cross-check - will be started 15~22.12.2017 (Issue [27](https://github.com/subutai-io/subutai-router/issues/27))