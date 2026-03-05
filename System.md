# Clocking system
**System scheme**
![alt](https://github.com/SirSalch/CuprumCore/blob/main/Readme%20Extensions/%20RCC%20Scheme.png?raw=true)
**HSI - Inner RC-oscillator**<br>
**HSE - External quartz** <br><br><br>
First of all, we configure the clock source for the entire microcontroller. There are two main sources of clocking, the first is an internal RC oscillator, it is inaccurate with an error of 1%-2% and depends on temperature, the second is a external quartz resonator, it is accurate and does not depend on external conditions.  <br><br>
Here we specify the source an external quartz resonator with a clock frequency of 8 megahertz.
```c++
setSourceClocking(EXTERNAL_QUARTZ, 8 /*mHz*/);
```
<br>
Then, switch System Mux to connect the system directly to HSE (Quartz)
<br>

```c++
setSystemMux(EXTERNAL);
```