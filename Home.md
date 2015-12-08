

EPICS IOC software derived from:
* Adafruit Motor & Servo Shield v1.0
* https://github.com/prjemian/cmd_response

velocity controlled ramp move of DC motor

* Only move one motor at a time
* Will not move motor if abs(time_ms) < t_min_ms
* in-motion flag provided
* STOP now capability provided

```
     -----------------------------------
 vt |        +-------------+            |
    |       /               \           |
    |      /                 \          |
    |     /                   \         |
    |    /                     \        |
 v0 |   +                       +       |
    |   |                       |       |
 0  +---+----+-------------+----+-------
        t0   t1            t2   t3
```

* ```poka:dcm:m1 time_s```   Run DC motor 1 for ```time_s``` seconds (negative to run in reverse)
* ```poka:dcm:m2 time_s```   Run DC motor 2 ...
* ```poka:dcm:m3 time_s```   Run DC motor 3 ...
* ```poka:dcm:m4 time_s```   Run DC motor 4 ...
* ```poka:dcm:moving```      Is motor moving?
* ```poka:dcm:stop.PROC```   Send value to this PV to STOP motor now
* ```poka:dcm:id```          Shows motor ID string (```DCMotorServer```)
* ```poka:dcm:version```     Shows motor firmware version string (such as: ```2015.1207.0```)
