While the core idea behind K40Nano was to provide a solid interface API. Some care was taken to exactly duplicate some of the math and speedcode numbers and methods of the Chinese software. However, for something it's clear these measurements are wrong. For example, the diagonal correction ratio adds an additional 26% to for diagonal rather than orthogonal strokes but clearly `sqrt(2) - 1` or 41% is correct. These values differ by about 12% overall and as such can be hard to detect. This can be done by burning through sheets of paper. And checking the depth of the diagonal vs. orthogonal cuts.

This means that the math in the Chinese software is suspect and as such needs to be verified. The conversion within K40Nano is precise with regard to correctly reflecting the speed requested to the chinese software and the speedcode it utilized. It is not however precise with regard the actual physical speeds. If the Chinese Software messed up the math, which they messed up elsewhere, it is impossible to detect this in software alone. It's entirely reasonable to know that 2 mm/s is the same in both the original software and K40Nano, however without physical measuring the actual speed this is not actually something we can know.

Using a camera I conducted preliminary experiments on my Nano-M2 board, in each test I drew 1 inch square, the total travel distance is 4 inches:

* 2mm/s should take 50.8 seconds.
    * Experimental result: 55.1 ± 0.13 seconds
    * This means it was travelling at 1.84392015 mm/s
    * This is an error of 7.8039925 %
* 5mm/s should take 20.32 seconds.
    * Experimental result: 22.1 ± 0.13 seconds
    * This means it was travelling at 4.59728507 mm/s
    * This is an error of 8.0542986 %
* 10mm/s should take 10.16 seconds.
    * Experimental result: 10.28 ± 0.13 seconds
    * This means it was travelling at 9.88326848 mm/s
    * This is an error of 1.1673152 %
* 20 mm/s should take 5.08 seconds.
    * Experimental result: 5.13 ± 0.13 seconds.
    * This means it was travelling at 19.8050682 mm/s
    * This is an error of 0.974659 %

Since I am using a camera at 30 frames per second, I have an error range of about 4 frames. That's about 0.13 seconds. In the case of the 10mm/s and 20mm/s times these are within those ranges. However the 2mm/s and 5mm/s values are so far outside the correct range and with much more time to average it out, that these speeds are almost certainly in error. The speed code equation changes at 7mm/s at the start of suffix-C notation. This means that speeds at that range are almost certainly in error. And seem to be ~8% slower than the advertised speed.

This means further research is required.

* 50 ,  (54260, 2, 51, 31, 0) , 220.908967018 ,  1810.70060396 , 71.2874253528
* 40 ,  (52719, 2, 41, 49, 0) , 276.245445967 ,  1447.98767125 , 57.0073886321
* 30 ,  (50155, 2, 31, 86, 0) , 368.197537899 ,  1086.3733698 , 42.7706051103
* 20 ,  (45023, 1, 21, 191, 0) , 551.818667173 ,  724.875803947 , 28.5384174782
* 10 ,  (29632, 1, 11, 730, 0) , 1102.64568996 ,  362.76385392 , 14.2820414929

1.427 ... 1.426
* 6 ,  (61253, 0, 7, 159, 0) , 92.182819128 ,  216.960168817 , 8.54173892978
* 5 ,  (60398, 0, 6, 223, 0) , 110.673449993 ,  180.711814814 , 7.11463837851
* 4 ,  (59114, 0, 5, 335, 0) , 138.305717945 ,  144.607181085 , 5.69319610571
* 3 ,  (56976, 0, 4, 558, 0) , 184.20176506 ,  108.576592594 , 4.27466899975
* 2 ,  (52701, 0, 3, 1116, 0) , 276.145143032 ,  72.425680859 , 2.85140475823

Which means the actual effective speed of these values is too fast by 42.65% or so. This is really close to sqrt(2). Like if you naively measured the speed of the device over a diagonal distance and then divided the distance traveled which would be sqrt(2) longer but ignored that the same time to go orthogonal as diagonal given the two stepper motors just fire at the same time. You'd actually end up with matching numbers.

At speed, 25, varying the angles at the correct ratio of `sqrt(2) - 1`
* speed, angle, speed_code_values, time in seconds, mils / sec, mm/s, error.

* 25 , 5 , (48103, 1, 26, 196, 0) , 44.3425989151 , 887.859551836 , 34.955100466 1.39820401864
* 25 , 15 , (48103, 1, 26, 196, 0) , 43.7402508259 , 900.086287953 , 35.4364680296 1.41745872119
* 25 , 25 , (48103, 1, 26, 196, 0) , 55.9556670189 , 703.592720764 , 27.7005008175 1.1080200327
* 25 , 35 , (48103, 1, 26, 196, 0) , 51.444327116 , 765.293322065 , 30.129658349 1.20518633396
* 25 , 45 , (48103, 1, 26, 196, 0) , 44.5538811684 , 883.649167425 , 34.7893373002 1.39157349201
* 25 , 55 , (48103, 1, 26, 196, 0) , 51.4915139675 , 764.592006847 , 30.1020475137 1.20408190055
* 25 , 65 , (48103, 1, 26, 196, 0) , 55.9419279099 , 703.765520263 , 27.7073039474 1.10829215789
* 25 , 75 , (48103, 1, 26, 196, 0) , 43.6824159622 , 901.2779887 , 35.4833853819 1.41933541528
* 25 , 85 , (48103, 1, 26, 196, 0) , 44.563434124 , 883.45974169 , 34.7818795941 1.39127518376

at d_ratio 0.2611990
* 25 , 5 , (48103, 1, 26, 123, 0) , 44.1964480877 , 890.795566238 , 35.0706915842 1.40282766337
* 25 , 15 , (48103, 1, 26, 123, 0) , 43.5125789642 , 904.795830014 , 35.6218830714 1.42487532286
* 25 , 25 , (48103, 1, 26, 123, 0) , 50.0358419418 , 786.835965422 , 30.9777939142 1.23911175657
* 25 , 35 , (48103, 1, 26, 123, 0) , 45.8136320114 , 859.351207741 , 33.8327247142 1.35330898857
* 25 , 45 , (48103, 1, 26, 123, 0) , 39.7720098495 , 989.892141457 , 38.9721315534 1.55888526214
* 25 , 55 , (48103, 1, 26, 123, 0) , 45.8398649693 , 858.859423482 , 33.8133631292 1.35253452517
* 25 , 65 , (48103, 1, 26, 123, 0) , 50.0475931168 , 786.651216336 , 30.9705203282 1.23882081313
* 25 , 75 , (48103, 1, 26, 123, 0) , 43.4340279102 , 906.432166074 , 35.686305751 1.42745223004
* 25 , 85 , (48103, 1, 26, 123, 0) , 44.4919269085 , 884.879634028 , 34.8377808673 1.39351123469
