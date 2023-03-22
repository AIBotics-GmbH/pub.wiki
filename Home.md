
|SHAPE          | Device |Notes | Latency/RTF* (Python)| Bandwidth**(Python)| Latency/RTF* (C++)| Bandwidth**(C++)
| ------------- | ------------- |------------- |-------------         |-------------                      |------------- |------------- |
|[[2, 1]|CUDA|no_grad=True, eval=True |107.09us  = 93.38 RTF|1_624_036|30.1 us = 332.23 RTF| not measured |
|[[2, 1]|CUDA|no_grad=True, eval=False |97.35us  = 102.72 RTF|1_685_914|31.3 us = 319.49 RTF| not measured |
|[[2, 1]|CUDA|no_grad=False, eval=True |116.64us  = 85.73 RTF|1_754_078|52.9 us = 189.04 RTF| not measured |
|[[2, 1]|CUDA|no_grad=False, eval=False |125.74us  = 79.53 RTF|1_709_402|52.5 us = 190.48 RTF| not measured |
|[[2, 1]|CPU|no_grad=True, eval=True |55.74us  = 179.40 RTF|2_705_262|14.9 us = 671.14 RTF| not measured |
|[[2, 1]|CPU|no_grad=True, eval=False |53.21us  = 187.93 RTF|2_812_148|7.3 us = 1369.86 RTF| not measured |
|[[2, 1]|CPU|no_grad=False, eval=True |72.82us  = 137.32 RTF|2_854_696|15.0 us = 666.67 RTF| not measured |
|[[2, 1]|CPU|no_grad=False, eval=False |70.96us  = 140.92 RTF|2_767_017|13.3 us = 751.88 RTF| not measured |
|[[98, 8]|CUDA|no_grad=True, eval=True |96.99us  = 103.10 RTF|1_728_907|29.4 us = 340.14 RTF| not measured |
|[[98, 8]|CUDA|no_grad=True, eval=False |101.88us  = 98.15 RTF|1_730_852|27.3 us = 366.30 RTF| not measured |
|[[98, 8]|CUDA|no_grad=False, eval=True |116.65us  = 85.73 RTF|1_742_009|33.3 us = 300.30 RTF| not measured |
|[[98, 8]|CUDA|no_grad=False, eval=False |122.36us  = 81.73 RTF|1_639_210|34.0 us = 294.12 RTF| not measured |
|[[98, 8]|CPU|no_grad=True, eval=True |70.17us  = 142.51 RTF|1_248_985|18.9 us = 529.10 RTF| not measured |
|[[98, 8]|CPU|no_grad=True, eval=False |71.03us  = 140.79 RTF|1_792_436|12.8 us = 781.25 RTF| not measured |
|[[98, 8]|CPU|no_grad=False, eval=True |100.49us  = 99.51 RTF|1_824_984|16.9 us = 591.72 RTF| not measured |
|[[98, 8]|CPU|no_grad=False, eval=False |100.61us  = 99.39 RTF|1_843_488|16.2 us = 617.28 RTF| not measured |
|[[98, 128, 8]|CUDA|no_grad=True, eval=True |140.07us  = 71.39 RTF|1_181_195|58.1 us = 172.12 RTF| not measured |
|[[98, 128, 8]|CUDA|no_grad=True, eval=False |142.61us  = 70.12 RTF|1_164_144|52.8 us = 189.39 RTF| not measured |
|[[98, 128, 8]|CUDA|no_grad=False, eval=True |184.82us  = 54.11 RTF|1_197_963|77.0 us = 129.87 RTF| not measured |
|[[98, 128, 8]|CUDA|no_grad=False, eval=False |179.32us  = 55.77 RTF|1_145_607|66.2 us = 151.06 RTF| not measured |
|[[98, 128, 8]|CPU|no_grad=True, eval=True |120.26us  = 83.15 RTF|325_087|32.9 us = 303.95 RTF| not measured |
|[[98, 128, 8]|CPU|no_grad=True, eval=False |113.20us  = 88.34 RTF|368_772|31.4 us = 318.47 RTF| not measured |
|[[98, 128, 8]|CPU|no_grad=False, eval=True |183.86us  = 54.39 RTF|321_166|37.9 us = 263.85 RTF| not measured |
|[[98, 128, 8]|CPU|no_grad=False, eval=False |163.30us  = 61.24 RTF|350_042|38.1 us = 262.47 RTF| not measured |
|[[98, 128, 128, 8]|CUDA|no_grad=True, eval=True |178.23us  = 56.11 RTF|856_751|74.8 us = 133.69 RTF| not measured |
|[[98, 128, 128, 8]|CUDA|no_grad=True, eval=False |178.65us  = 55.98 RTF|877_347|75.4 us = 132.63 RTF| not measured |
|[[98, 128, 128, 8]|CUDA|no_grad=False, eval=True |230.73us  = 43.34 RTF|884_369|95.2 us = 105.04 RTF| not measured |
|[[98, 128, 128, 8]|CUDA|no_grad=False, eval=False |214.35us  = 46.65 RTF|898_392|122.4 us = 81.70 RTF| not measured |
|[[98, 128, 128, 8]|CPU|no_grad=True, eval=True |191.50us  = 52.22 RTF|182_284|46.6 us = 214.59 RTF| not measured |
|[[98, 128, 128, 8]|CPU|no_grad=True, eval=False |189.65us  = 52.73 RTF|196_680|48.3 us = 207.04 RTF| not measured |
|[[98, 128, 128, 8]|CPU|no_grad=False, eval=True |220.10us  = 45.43 RTF|203_300|57.7 us = 173.31 RTF| not measured |
|[[98, 128, 128, 8]|CPU|no_grad=False, eval=False |213.82us  = 46.77 RTF|209_650|57.8 us = 173.01 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=True |269.95us  = 37.04 RTF|545_435|134.9 us = 74.13 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=False |257.56us  = 38.83 RTF|584_556|124.5 us = 80.32 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=True |329.95us  = 30.31 RTF|572_197|150.9 us = 66.27 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=False |323.98us  = 30.87 RTF|570_597|152.4 us = 65.62 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=True |276.91us  = 36.11 RTF|118_597|84.8 us = 117.92 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=False |296.28us  = 33.75 RTF|96_195|82.1 us = 121.80 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=True |341.54us  = 29.28 RTF|113_819|97.4 us = 102.67 RTF| not measured |
|[[98, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=False |351.45us  = 28.45 RTF|109_176|99.7 us = 100.30 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=True |402.66us  = 24.83 RTF|343_106|238.1 us = 42.00 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=False |407.59us  = 24.53 RTF|342_027|214.5 us = 46.62 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=True |544.17us  = 18.38 RTF|328_477|267.1 us = 37.44 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=False |514.17us  = 19.45 RTF|329_582|286.1 us = 34.95 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=True |531.87us  = 18.80 RTF|64_519|155.3 us = 64.39 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=False |548.16us  = 18.24 RTF|57_022|219.7 us = 45.52 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=True |579.25us  = 17.26 RTF|65_199|188.0 us = 53.19 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=False |526.04us  = 19.01 RTF|66_100|182.0 us = 54.95 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=True |837.40us  = 11.94 RTF|160_438|505.2 us = 19.79 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=True, eval=False |733.78us  = 13.63 RTF|195_865|463.1 us = 21.59 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=True |858.26us  = 11.65 RTF|198_807|614.7 us = 16.27 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CUDA|no_grad=False, eval=False |878.05us  = 11.39 RTF|200_304|523.8 us = 19.09 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=True |865.00us  = 11.56 RTF|32_669|290.3 us = 34.45 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=True, eval=False |854.39us  = 11.70 RTF|32_912|387.7 us = 25.79 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=True |1032.76us  = 9.68 RTF|32_309|442.5 us = 22.60 RTF| not measured |
|[[98, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 128, 8]|CPU|no_grad=False, eval=False |992.52us  = 10.08 RTF|32_427|420.0 us = 23.81 RTF| not measured |
|[[98, 1024, 1024, 8]|CUDA|no_grad=True, eval=True |211.55us  = 47.27 RTF|771_129|110.8 us = 90.25 RTF| not measured |
|[[98, 1024, 1024, 8]|CUDA|no_grad=True, eval=False |223.21us  = 44.80 RTF|767_931|108.4 us = 92.25 RTF| not measured |
|[[98, 1024, 1024, 8]|CUDA|no_grad=False, eval=True |269.86us  = 37.06 RTF|624_532|131.1 us = 76.28 RTF| not measured |
|[[98, 1024, 1024, 8]|CUDA|no_grad=False, eval=False |255.92us  = 39.07 RTF|695_217|162.8 us = 61.43 RTF| not measured |
|[[98, 1024, 1024, 8]|CPU|no_grad=True, eval=True |705.08us  = 14.18 RTF|79_855|206.0 us = 48.54 RTF| not measured |
|[[98, 1024, 1024, 8]|CPU|no_grad=True, eval=False |653.89us  = 15.29 RTF|62_409|201.1 us = 49.73 RTF| not measured |
|[[98, 1024, 1024, 8]|CPU|no_grad=False, eval=True |719.00us  = 13.91 RTF|70_946|223.7 us = 44.70 RTF| not measured |
|[[98, 1024, 1024, 8]|CPU|no_grad=False, eval=False |689.78us  = 14.50 RTF|80_710|208.2 us = 48.03 RTF| not measured |
|[[98, 2048, 2048, 8]|CUDA|no_grad=True, eval=True |224.82us  = 44.48 RTF|725_900|140.8 us = 71.02 RTF| not measured |
|[[98, 2048, 2048, 8]|CUDA|no_grad=True, eval=False |221.40us  = 45.17 RTF|717_154|133.0 us = 75.19 RTF| not measured |
|[[98, 2048, 2048, 8]|CUDA|no_grad=False, eval=True |274.34us  = 36.45 RTF|753_154|157.1 us = 63.65 RTF| not measured |
|[[98, 2048, 2048, 8]|CUDA|no_grad=False, eval=False |272.34us  = 36.72 RTF|765_433|138.6 us = 72.15 RTF| not measured |
|[[98, 2048, 2048, 8]|CPU|no_grad=True, eval=True |1165.53us  = 8.58 RTF|24_523|668.1 us = 14.97 RTF| not measured |
|[[98, 2048, 2048, 8]|CPU|no_grad=True, eval=False |1271.66us  = 7.86 RTF|29_798|651.5 us = 15.35 RTF| not measured |
|[[98, 2048, 2048, 8]|CPU|no_grad=False, eval=True |1901.12us  = 5.26 RTF|23_604|601.7 us = 16.62 RTF| not measured |
|[[98, 2048, 2048, 8]|CPU|no_grad=False, eval=False |1403.17us  = 7.13 RTF|31_276|594.7 us = 16.82 RTF| not measured |
|[[98, 4096, 4096, 8]|CUDA|no_grad=True, eval=True |218.91us  = 45.68 RTF|759_878|121.9 us = 82.03 RTF| not measured |
|[[98, 4096, 4096, 8]|CUDA|no_grad=True, eval=False |216.68us  = 46.15 RTF|768_315|141.7 us = 70.57 RTF| not measured |
|[[98, 4096, 4096, 8]|CUDA|no_grad=False, eval=True |273.03us  = 36.63 RTF|745_796|140.7 us = 71.07 RTF| not measured |
|[[98, 4096, 4096, 8]|CUDA|no_grad=False, eval=False |279.93us  = 35.72 RTF|737_409|248.8 us = 40.19 RTF| not measured |
|[[98, 4096, 4096, 8]|CPU|no_grad=True, eval=True |3488.73us  = 2.87 RTF|9_572|2062.9 us = 4.85 RTF| not measured |
|[[98, 4096, 4096, 8]|CPU|no_grad=True, eval=False |2479.11us  = 4.03 RTF|9_331|2086.1 us = 4.79 RTF| not measured |
|[[98, 4096, 4096, 8]|CPU|no_grad=False, eval=True |2460.76us  = 4.06 RTF|10_246|1854.4 us = 5.39 RTF| not measured |
|[[98, 4096, 4096, 8]|CPU|no_grad=False, eval=False |2555.81us  = 3.91 RTF|9_847|2009.2 us = 4.98 RTF| not measured |
|[[98, 8192, 8192, 8]|CUDA|no_grad=True, eval=True |211.09us  = 47.37 RTF|759_503|115.6 us = 86.51 RTF| not measured |
|[[98, 8192, 8192, 8]|CUDA|no_grad=True, eval=False |217.79us  = 45.92 RTF|762_369|110.0 us = 90.91 RTF| not measured |
|[[98, 8192, 8192, 8]|CUDA|no_grad=False, eval=True |319.94us  = 31.26 RTF|597_389|135.6 us = 73.75 RTF| not measured |
|[[98, 8192, 8192, 8]|CUDA|no_grad=False, eval=False |287.53us  = 34.78 RTF|763_009|133.0 us = 75.19 RTF| not measured |
|[[98, 8192, 8192, 8]|CPU|no_grad=True, eval=True |16483.20us  = 0.61 RTF|3_078|23578.6 us = 0.42 RTF| not measured |
|[[98, 8192, 8192, 8]|CPU|no_grad=True, eval=False |16731.88us  = 0.60 RTF|3_327|19461.0 us = 0.51 RTF| not measured |
|[[98, 8192, 8192, 8]|CPU|no_grad=False, eval=True |17052.81us  = 0.59 RTF|2_888|17279.1 us = 0.58 RTF| not measured |
|[[98, 8192, 8192, 8]|CPU|no_grad=False, eval=False |15389.53us  = 0.65 RTF|2_934|16399.1 us = 0.61 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CUDA|no_grad=True, eval=True |361.02us  = 27.70 RTF|457_258|232.3 us = 43.05 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CUDA|no_grad=True, eval=False |369.02us  = 27.10 RTF|463_242|216.4 us = 46.21 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CUDA|no_grad=False, eval=True |457.19us  = 21.87 RTF|461_021|259.2 us = 38.58 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CUDA|no_grad=False, eval=False |474.26us  = 21.09 RTF|455_270|265.2 us = 37.71 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CPU|no_grad=True, eval=True |54192.31us  = 0.18 RTF|1_124|55968.4 us = 0.18 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CPU|no_grad=True, eval=False |58072.07us  = 0.17 RTF|1_171|52146.5 us = 0.19 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CPU|no_grad=False, eval=True |59299.74us  = 0.17 RTF|1_117|53039.6 us = 0.19 RTF| not measured |
|[[98, 8192, 8192, 8192, 8192, 8]|CPU|no_grad=False, eval=False |54849.16us  = 0.18 RTF|1_043|54089.6 us = 0.18 RTF| not measured |

