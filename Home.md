Welcome to the Jackal-Wiki!

This is a guide being built for new users of the Jackal wanting a better understanding of how to use the robot. We will also include information about doing remote development for robotics in general and some tips for using ssh, x11, etc. 

## SSH
guides to use ssh can be found in the pamplet from Clearpath, but we will include a quick summary here.
Steps:
1. Ensure you and the robot are on the same network. Usually this is Wavlink5G or a local ethernet connection.
2. use `ssh administrator@192.168.<router-specific-number>.<device-specific-number>` Where `router-specific-number` (`10` for Wavlink5G, `131` for ethernet) is shared by both devices, either from the router or from a static ip you set on your ethernet connection. As an example, if your local ethernet address is `192.168.50.10` you will not be able to ssh to the jackal because the `router-specific-number` is different. `device-specific-number` is like a device id, which should be labeled on the jackal, if you are using ethernet, it is always `1`. For example, connecting over ethernet would be `ssh administrator@192.168.131.1` 
3. use `ssh -X ...` to allow for x11 forwarding 

## TFs
To create a pdf for the TF tree of the robot:

`rosrun tf2_tools view_frames.py`

## Jackal Ros service

##
### 