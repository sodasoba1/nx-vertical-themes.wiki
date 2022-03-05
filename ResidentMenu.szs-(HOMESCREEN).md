# Battery


## blyt/BatteryConsole.bflyt

>### *Inner battery color*
>
> `RootPane -> N_Root -> N_00 -> N_GaugeNml [pan 1] -> P_GaugeNml [pic 1]`
>
>### *Charge Icon Color*
>
> `RootPane -> N_Root -> N_00 -> P_Charge [pic 1]`
>
>### *outer battery color*
>
> `RootPane -> N_Root -> P_Ico00 [pic 1]`
>

## blyt/Hud.bflyt

>### *Rotate Battery:* 
>
>`RootPane -> N_Root -> L_BatteryConsole [prt 1]`

## blyt/HudBatteryNum.bflyt

>### Battery Percent color:* 
>
>`RootPane -> N_Root -> P_Per [pic 1]`





# Time-HUD


## blyt/GTNumL.bflyt

>### *Time Number Color:* 

>`RootPane -> P_GTNum_00 [pic1]`

## blyt/GTNumM.bflyt

>`RootPane -> P_GTNum_00 [pic1]`

## blyt/HudTime.bflyt

### *Time colon:* 

`RootPane -> N_Root -> N_Mark -> P_Colon [pic 1]`





# Connection Icons


## blyt/HudSignal.bflyt

>### *Plane Icon:*
>
>`RootPane -> P_Plane [pic 1]`
>
>### *Wifi/ethernet:*
>
>`RootPane -> N_Signal -> P_Wifi // P_Local // P_WireLine`





# *Game Icon Text:*


## blyt/RdtBalloon.bflyt

>### Game Text Colour
>
>`RootPane -> N_Root -> N_Trans [pan 1] -> N_Scissor [pan1] -> N_offset -> P_Color [pic 1]`

## blyt/RdtBalloonSystemApplet.bflyt

>### System Icon Text:  ?? untested ??*
>
>`RootPane -> N_Root -> N_Trans [pan 1] -> T_Main [txt 1]`




# *User Suspend text* 

eg (playericon) (playing)

## blyt/RdtBtnIconGame.bflyt

>### *text Color*
>
>`Materials -> 2:T_Suspend`
>
>BackgroundColor (RGB) 255;255;255 (would be white)

>### *background color of suspend text:*
>
>`Materials -> 12:P_Suspend_00`
>
>BackgroundColor (RGB) 0;0;0 (is black)
>
>generally choose a darker color




# System Icons:


## blyt/RdtBtnCtrl.bflyt

>### *Controller icon:*
>
>*Background color opacity* (RGBA) 255;255;255;AAA (0-255 for opacity)
>
>`Materials -> 9: P_PictBase`
> (change background not foreground)

>### *Controller Icon color*
>
>because I replace the icon i only need to change 1 icon setting
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> N_Pict [pan 1] -> P_Form [pic 1]`


## blyt/RdtBtnFullLauncher.bflyt

>### *All Apps Icon:*
>
>*background circle opacity* (RGBA) 255;255;255;AAA (0-255 for opacity)
>
>`Materials -> 12: P_PictBase (change background not foreground)`

>*background circle color:*
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> P_PicBase [pic 1]`

>*background tile color(s)* P_Pict_00/01/02/03
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> N_Pict [pan1] -> P_Pict_00 [pic1]`



## blyt/RdtBtnPvr.bflyt

>### *Album Icon*
>
>*Background color opacity* (RGBA) 255;255;255;AAA (0-255 for opacity)
>
>`Materials -> 7: P_PictBase` 
>(change background not foreground)

>*Icon Color*
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> N_00 [pan1] -> P_Pict_00 [pic1]`



## blyt/RdtBtnSet.bflyt

>### *Settings Icon*
>
>*Background color opacity* (RGBA) 255;255;255;AAA (0-255 for opacity)
>
>`Materials -> 3: P_PictBase` (change background not foreground)

>*background color*
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> P_PictBase [pic 1]`

>*icon color*
>
>`RootPane -> N_Root [pan 1] -> N_DecideKey [pan 1] -> N_DecideTouch [pan1] -> N_PicRotate [pan1] -> N_PictPos [pan1] -> P_Pict [pic1]`