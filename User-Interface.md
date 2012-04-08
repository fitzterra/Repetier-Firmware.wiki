# User Interface

It is possible to control all operations of the printer over a serial line. But if you want a stand alone printer or simple some additional way of input, you can use the user interface methods offered by the firmware.

The simplest addition is a single LCD, which shows some current data like extruder/bed temperature or z-level. If you want some methods of input, you can add keys. The minimum required is three signals. You can use a rotary encoder with push button function or three plain push buttons. The addition of a complete key matrix up to 4x4 buttons is also possible. For acoustic feedback, a piezo buzzer can be added.

The current implementation supports direct connection to IO pins of your Arduino or an indirect connection over I2C to a PCF8574 chip, where the display and keys/buzzer are connected. You need one chip for the display and one for the keys and buzzer. If you have the pins, use direct connection. It is much faster and less error prone.

## Hardware connection

### Display

### Keys

### Piezo Buzzer

## Configuration

All configurations of the user interface are done in uiconfig.h.

### Concept

The firmware uses a very flexible concept for the user interface. The key behind all this is a flexible output command and assignable actions. So how does it work? Everywhere, where you can define some output you can include place holder for special values like current temperature or z-position. It doesn't really matter for which function the output was meant, you can show the temperature in the x-position menu if you like.
These placeholder always consist of three chars, beginning with a %. The following two letter determine the information shown. 

_List of placeholder_

%ec : Current extruder temperature  
%eb : Current heated bed temperature  
%e0..9 : Temp. of extruder 0..9  
%er : Extruder relative mode  
%Ec : Target temperature of current extruder  
%Eb : Target temperature of heated bed  
%E0-9 : Target temperature of extruder 0..9  
%os : Status message  
%oe : Error message  
%oB : Buffer length  
%oc : Connection baudrate  
%o0..9 : Output level extruder 0..9 is % including %sign.  
%oC : Output level current extruder  
%ob : Output level heated bed  
%%% : The % char  
%x0 : X position  
%x1 : Y position  
%x2 : Z position  
%x3 : Current extruder position  
%sx : State of x min endstop.  
%sX : State of x max endstop.  
%sy : State of y min endstop.  
%sY : State of y max endstop.  
%sz : State of z min endstop.  
%sZ : State of z max endstop.  
%do : Debug echo state.  
%di : Debug info state.  
%de : Debug error state.  
%dd : Debug dry run state.  
%O0 : OPS mode = 0  
%O1 : OPS mode = 1  
%O2 : OPS mode = 2  
%Or : OPS retract distance  
%Ob : OPS backslash distance  
%Od : OPS min distance  
%Oa : OPS move after  
%ax : X acceleration during print moves  
%ay : Y acceleration during print moves  
%az : Z acceleration during print moves  
%aX : X acceleration during travel moves  
%aY : Y acceleration during travel moves  
%aZ : Z acceleration during travel moves  
%aj : Max. jerk  
%aJ : Max. Z-jerk  
%fx : Max. feedrate x direction  
%fy : Max. feedrate y direction  
%fz : Max. feedrate z direction  
%fe : Max. feedrate current extruder  
%fX : Homing feedrate x direction  
%fY : Homing feedrate y direction  
%fZ : Homing feedrate z direction  
%Sx : Steps per mm x direction  
%Sy : Steps per mm y direction  
%Sz : Steps per mm z direction  
%Se : Steps per mm current extruder  
%is : Stepper inactive time in seconds  
%ip : Max. inactive time in seconds  
%X0..9 : Extruder selected marker  
%Xi : PID I gain  
%Xp : PID P gain  
%Xd : PID D gain  
%Xm : PID drive min  
%XM : PID drive max  
%XD : PID max  
%Xw : Extruder watch period in seconds  
%Xh : Extruder heat manager (BangBang/PID)  
%Xa : Advance K value  
%Xx : x offset in steps  
%Xy : y offset in steps  
%Xf : Extruder max. start feedrate  
%XF : Extruder max. feedrate  
%XA : Extruder max. acceleration  

Notice: Some values are only available, if the matching functions are included. E.g. the PID values are only possible if you compiled with PID support.

### Display

### Keys

### Buzzer