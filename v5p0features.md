
# Overview
This document is a discussion/working list page for the expected features that will be part of the v5.0 (Ostrander) release of GridLAB-D.

# New Features
* Incorporation of common auto-build/CI processes - Need to find an expert here at the Lab, both to see if it is helpful/relevant and how to implement it.
* [#1343 - Add "all deltamode" type flag to generators module](https://github.com/gridlab-d/gridlab-d/issues/1343) - Frank
* [#1339 - fault_check topology checking and enable_frequency_dependence need nuance](https://github.com/gridlab-d/gridlab-d/issues/1339) - Frank
* [#1323 - Enable schedule/player transforms in deltamode](https://github.com/gridlab-d/gridlab-d/issues/1323) - Frank
* [#1259 - Add NSRDB PSM support for weather data](https://github.com/gridlab-d/gridlab-d/issues/1259) - Fred
* [#1287 - Create deltamode lockout for first QSTS timestep](https://github.com/gridlab-d/gridlab-d/issues/1287) - Frank
* [#1175 - Implement multi-layer water heater model](https://github.com/gridlab-d/gridlab-d/issues/1175) - Andy
* [#1279 - HELICS 3.x support](https://github.com/gridlab-d/gridlab-d/issues/1279) - Andy
  * [#1302 - Unit conversion bug with HELICS integration](https://github.com/gridlab-d/gridlab-d/issues/1302) - Andy
  * [#1299 - HELICS: Bug when commanding regulator taps from another federate](https://github.com/gridlab-d/gridlab-d/issues/1299) - Andy
  * [#1253 - Add better error message when period set < 1s](https://github.com/gridlab-d/gridlab-d/issues/1253) - Andy
  * [#1241 - Utilize HELICS cpp98 library](https://github.com/gridlab-d/gridlab-d/issues/1241) - Andy
  * [#1230 - Add GridAPP-D message format translation to helics_msg](https://github.com/gridlab-d/gridlab-d/issues/1230) - Andy
  * [#1209 - HELICS-GLD - Enable the ability to swap between QSTS and deltamode](https://github.com/gridlab-d/gridlab-d/issues/1209) - Andy
* [#1319 - Implement fixed-point current-injection powerflow solver](https://github.com/gridlab-d/gridlab-d/issues/1319) - 95% of the way done. - Frank
  * [#1347 - Updated fault inducing/`eventgen` process](https://github.com/gridlab-d/gridlab-d/issues/1347) - Frank
  * [#1348 - Updated fault current calculations](https://github.com/gridlab-d/gridlab-d/issues/1348) - Frank
  * [#1349 - Updated simple protective devices](https://github.com/gridlab-d/gridlab-d/issues/1349) - Frank
* [`cmake`-based build process, started in features/1091](https://github.com/gridlab-d/gridlab-d/issues/1174) - ???? Maybe Mark, maybe Mitch
  * [#905 - autoconf.ac update to better support mysql](https://github.com/gridlab-d/gridlab-d/issues/905)
  * [#361 - Standardize tree for automake platform](https://github.com/gridlab-d/gridlab-d/issues/361)
* [#1350 - Modernize tape module](https://github.com/gridlab-d/gridlab-d/issues/1350) - Fred
  * [#1336 - multi-property players do not work in deltamode](https://github.com/gridlab-d/gridlab-d/issues/1336) - Fred
  * [#907 - interval < -1 causes recorder to hang](https://github.com/gridlab-d/gridlab-d/issues/907) - Fred

# Bug Fixes
* [#1341 - SWING-bus with DER in islanded configuration may not report power correctly (deltamode)](https://github.com/gridlab-d/gridlab-d/issues/1341) - Frank
* [#1318 - inverter_dyn 1547 checks do not work for childed powerflow objects](https://github.com/gridlab-d/gridlab-d/issues/1318) - Frank
* [#1315 - Update taxonomy feeder files for triplex_load devices](https://github.com/gridlab-d/gridlab-d/issues/1315) - Fred
* [#1297 - Incorrect compare tests in gldcore/compare.c](https://github.com/gridlab-d/gridlab-d/issues/1297) - Fred
* [#1155 - Wind speed unit conversion may be wrong](https://github.com/gridlab-d/gridlab-d/issues/1155) - Mitch
* [#1123 - Water heater heat pump mode does not appear to properly follow set points](https://github.com/gridlab-d/gridlab-d/issues/1123) - Andy
* [#1104 - Autotest err and exc tests return pass when test model passes](https://github.com/gridlab-d/gridlab-d/issues/1104) - Trevor
* [#1038 - Fix C/C++ Warnings during build](https://github.com/gridlab-d/gridlab-d/issues/1038) - Mitch (1091 may have some fixes that haven't been merged into develop)
* [#962 - Support Mac OS Line Endings](https://github.com/gridlab-d/gridlab-d/issues/962) - Trevor
* [#881 - Transition from daylight savings to standard time for US time zones](https://github.com/gridlab-d/gridlab-d/issues/881) - Andy
* [#854 - Numerous compiler warning come out of newer version of gcc](https://github.com/gridlab-d/gridlab-d/issues/854) - Mitch
* [#725 - Troubleshooting source link goes to the wrong repository](https://github.com/gridlab-d/gridlab-d/issues/725) - Andy

# Other
* [#1288 - Remove deprecated properties](https://github.com/gridlab-d/gridlab-d/issues/1288) - Trevor
* [#822 - Merge misc small fixes from ticket 697 to 3.1](https://github.com/gridlab-d/gridlab-d/issues/822) - Andy
* [#1351 - Deprecate MATLAB-link support](https://github.com/gridlab-d/gridlab-d/issues/1351) - Andy
  * [#1328 - MATLAB_link] - Add check for semi-colon on "non-needed" properties to help debug](https://github.com/gridlab-d/gridlab-d/issues/1328) - Andy
  * [#1217 - MATLAB Link: double_array functionality](https://github.com/gridlab-d/gridlab-d/issues/1217) - Andy
  * [#1168 - MATLAB R2018a does not appear to work with GridLAB-D](https://github.com/gridlab-d/gridlab-d/issues/1168) - Andy
  * [#984 - Enable cmex support for matlab](https://github.com/gridlab-d/gridlab-d/issues/984) - Andy
  * [#909 - enable glxmatlab in release](https://github.com/gridlab-d/gridlab-d/issues/909) - Andy
  * [#879 - Autoconf mangling MATLAB configuration on MacOSX](https://github.com/gridlab-d/gridlab-d/issues/879) - Andy
  * [#659 - Suggested Matlab link upgrades](https://github.com/gridlab-d/gridlab-d/issues/659) - Andy
  * [#639 - Matlab link does not respect global access control when importing values](https://github.com/gridlab-d/gridlab-d/issues/639) - Andy

