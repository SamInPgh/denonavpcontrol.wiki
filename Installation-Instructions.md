This page describes how to install and configure the [Denon AVP/AVR Control](https://github.com/aesculus/denonavpcontrol) plugin for the [Logitech Media Server](http://www.mysqueezebox.com/download) .
# Setting Up the Squeezebox Player
This plugin assumes that each of the Squeezebox players you want to use with it is connected to an AVP/AVR via a digital connection to one of the Denon audio ports, and you have confirmed that audio can be heard from the player through the Denon to your speakers.

# Configuring the Denon
To configure a Denon AVP/AVR to work with the plugin you must:

  * Set a fixed IP Address for the AVP/AVR in your network
  * Turn 'Standby Mode Power Saving' to OFF
  * Have your Denon in Standby mode and not Off

# Installing the Plugin
## For SqueezeCenter 7.3+ or [Logitech Media Server](http://www.mysqueezebox.com/download) 7.7 and Greater
To install the plugin use the Plugin tab in the Settings menu and check **DENON AVP/AVR Control**, then **Apply**.
* Note: You will have to restart your LMS server, which it should prompt you to do
## For [SqueezeCenter](http://www.slimdevices.com/pi_features.html)  7.0 - 7.2
To install the plugin, download the zip file from the Downloads page.  Unzip the file, preserving the entire directory structure, into the plugins directory of your [Logitech Media Server](http://www.mysqueezebox.com/download).  Restart the [server](http://www.mysqueezebox.com/download) for the plugin to be recognized.

To remove the plugin from the server uncheck the [Denon AVP/AVR Control](https://github.com/aesculus/denonavpcontrol) plugin from the list of Plugins in the [Logitech Media Server](http://www.mysqueezebox.com/download) web control.

See the [SlimDevices](http://www.slimdevices.com/)  website for more information on how to install plugins.

# Configuring the Plugin
The [Denon AVP/AVR Control](https://github.com/aesculus/denonavpcontrol) plugin is completely configured from the [Logitech Media Server](http://www.mysqueezebox.com/download) Web GUI.  There is nothing to be done on the Squeezebox player. The settings are done via the server web application.

Once the plugin is installed and the [Logitech Media Server](http://www.mysqueezebox.com/download) has been restarted, you can configure the plugin for each of your SB players.  Note that you can have as many instances of the plugin as you have SB players.  The settings and control of each instance are specific to a particular player.  It is strongly suggested that you do not have more than one SB player control a given AVP/AVR zone.  You could, however, have multiple Denon amplifiers/zones in your system, each controlled separately by a different Squeezebox player and corresponding [Denon AVP/AVR Control](https://github.com/aesculus/denonavpcontrol) plugin instance.  The client audio control menu features of the plugin, aside from the preamp and channel level volume controls, are only valid for the Main zone of the AVP/AVR.

To configure the plugin:

* Restart the LMS after you have installed the plugin
* Access the Logitech Media Server Settings Web GUI.
* Choose the Player tab and the player you wish to configure
* Select the 'DENON AVP/AVR Control' menu tab

## Enable Plugin
You can toggle the use of the plugin on/off without having to remove it from the [Logitech Media Server](http://www.mysqueezebox.com/download). Check the box and the plugin will be enabled. Unchecking the box and the plugin will ignore any changes made while using the Squeezebox.

## IP Address of Denon AVP/AVR
You must enter the IP address (less the "http://") of your AVP/AVR (for example *127.0.0.1*).  Note for this plugin to work you will need to have a fixed IP address set for your AVP/AVR.  You will also need to configure the Denon networking to *turn off Power Saver* mode in the network settings.  Failure to do either of these will result in the plugin not being able to communicate with your AVP/AVR.  See the Denon/Marantz owners manual for instructions on making these settings.

Note: Beginning with v4.4.1, an optional port number can also be specified as part of the AVR's IP address, e.g. "127.0.0.1:pppp". If not specified, the port defaults to "23", the standard Telnet port. This feature is meant to allow the use of a serial-to-network bridge with older AVR's having only a serial port. In that case, the port number configured in the bridge would be specified, with the traffic being forwarded to the AVR's serial port.

## Delay to Turn AVP/AVR On
Enter the number of seconds you want to wait for after the Squeezebox is turned on before the AVP/AVR is activated.  If you change the state (i.e. turn it off) within this period, the plugin will not send the command to the amplifier and it will be essentially cancelled.  The default is zero seconds.

## Delay to put AVP/AVR in Standby
Enter the number of seconds you want to wait for after the Squeezebox is turned off before the AVP/AVR is put into standby.  If you change the state (ie turn it on) within this period, the plugin will not send the command to the amplifier and it will be essentially cancelled.  The default is zero seconds.

## Delay for Quick Select
Enter the number of seconds that you want the plugin to wait after powering on the AVP/AVR if a Quick Select has been chosen. The default is one second.

## Quick Select Option
Select which Quick Select option you would like the AVP to switch to when turning on the Squeezebox from the pull-down.  Choosing *Disabled* means the plugin will ignore this feature.  Note you must have preconfigured your Denon amplifier for the selected Quick Select option for this to be effective.  After a minimum of two seconds from a Power On command the plugin will request the amplifier to select one of up to five Quick Select options, if configured, and if supported by your AVP/AVR. Prior to V4.0, Quick Select was only supported for the main zone. All zones are supported in V4.0 and later.

## Zone Option
Select the Denon zone you wish the plugin to control.  You may choose between Main, Zone 2, Zone 3, and Zone 4, depending on your AVP/AVR's capabilities.  The plugin will default to Main. 

## Multichannel stereo configuration
This setting is used by the client plugin audio control menu to determine which channels to display in the *Channel Level Adjustment* menu.  Select the speaker configuration corresponding most closely to that of the AVR zone being controlled by the player. Use the default of *3.1* for systems that do not include surround speakers. Otherwise, choose the appropriate option from the list. 

* Note: All players controlling secondary AVP/AVR zones will ignore this setting and default to stereo mode.

## Maximum Volume of AVP/AVR
Enter the maximum volume you want the plugin to adjust the AVP/AVR to when making volume adjustments. 100% volume at the Squeezebox will be limited to this value on the AVP/AVR. It is suggested that you limit the volume to no more than 70 (-10dB).  The Squeezebox volume adjustments will vary from 0 (-80dB) on the Denon to whatever maximum setting you have chosen here.  What is displayed on the Squeezebox will be an approximate ratio of this range (subject to a slightly non-linear algorithm).  For example if you set the *Maximum Volume of AVP/AVR* to 80 (0dB), a 50% setting of the Squeezebox volume would result in the Denon AVP/AVR being set to about 40 (-40dB). 

## Enable Synching the Volume
If you wish to have the Denon AVP/AVR volume adjust the Squeezebox volume at each track change, enable this checkbox. This will allow volume changes on the Denon to change the Squeezebox volume indicator. Only available for the Main zone in releases prior to V4.1. All zones are supported in V4.1 and above.  The default is not to synch the volume except as noted below.  If you don't plan on adjusting the amplifier volume independent of using the Squeezebox adjustment, this will just cause extra commands to be processed by the Denon with no change to the volume indicator of the Squeezebox.

### Additional Comments on Volume Settings
Note that when the amplifier is first started, after about 5 seconds the plugin will match the Squeezebox volume to what is currently set on the AVP/AVR.  The AVP/AVR will not have its volume changed until you adjust it via the Squeezebox or [Logitech Media Server](http://www.mysqueezebox.com/download).  It is suggested that you set the *Volume Control* option of the Squeezebox Audio Settings to *Output level is fixed at 100%*.  This will allow all of your volume settings for the Squeezebox that is configured for this plugin to go directly to the Denon AVP/AVR.  This will also eliminate the Squeezebox from altering your audio signal with its DACs, thus resulting in a purer audio signal.

* Note: If you choose not to set your player to output 100% volume or you are connecting your player to the AVP/AVR via the stereo outputs, this plugin will not send any volume changes to the AVP/AVR. Volume will be controlled at the Squeezebox player and result in an attenuated signal being sent to the AVP/AVR. It will be up to you to set a reasonable volume on your amplifier to match the desired maximum output of your player. This value can be set initially via the AVR's Quick Select definition and subsequently modified using the *Preamp Volume* menu in the client plugin menu.

* Note: The plugin checks the status of the 100% Volume setting during the power on process and is also notified when the status is changed via LMS. It is advised that you make any change to this setting with the player at a low volume level in order to ensure you don't over-drive your speakers.

* Note: If you are using a native mobile application as your player device and your LMS version is less 7.7.x, you will need to make a modification to enable 100% volume output.  Refer to this forum item for more information: http://forums.slimdevices.com/showthread.php?t=77837 The current version of LMS eliminates the need for this patch if you set the player to output 100% Volume from the players menu. You must follow the instructions on the forum entry to patch your player to allow for 100% volume without using the menu.

* Note: If you are using the Android app Squeeze Ctrl to control the player, **DO NOT USE** the 100% volume feature unless you make a change to it's settings. **YOU CAN DAMAGE YOUR SPEAKERS**. Go to "Preferences->Controls->Fixed Volume Send Command" to set the client for 100% volume processing.

* Note: If you are using the Material Skin client, then make this change to support 100% output processing:  Settings->Server->Material Skin->Fixed volume players => 'Display standard volume control'.

## Enable Audio Settings Menus 
If you wish to be able to change various audio settings such as surround mode, room equalizer, dynamic equalizer, restorer, dynamic volume, and channel volume on the AVP/AVR during playback, select this checkbox.  An additional Denon AVP/AVR Control menu* will appear in the player menu (iPeng) or in the Settings menu (Squeezer).

* Note: Do to the nature of how the plugin's menu is supported on each of the app platforms, you will actually see two DenonAvpControl menus on the Settings menu of a controlled Squeezebox touch.

## Denon AVP Preamplifier
Select this checkbox ONLY if you are connecting this Squeezebox to a Denon AVP preamplifier. DO NOT select this option if you are using an AVR. Some of the menu commands for the AVP are different than for the AVRs and you will lose certain features if you select this inappropriately. The default is for the AVR.