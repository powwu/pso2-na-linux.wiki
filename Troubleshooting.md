# Press CTRL+F to search. If your issue is not shown here, [submit a new issue](https://github.com/powwu/pso2-na-linux/issues/new) and I will get back to you as soon as possible.

## Network 'default' not active
Follow [these instructions](https://blog.programster.org/kvm-missing-default-network).

## Black screen with OpenGL acceleration
If using an Intel iGPU, try making a virtual GPU via [https://wiki.archlinux.org/index.php/Intel_GVT-g](GVT-g).

## My game won't start!
Try [enabling the hidden Administrator account](https://www.technipages.com/windows-administrator-account-login-screen), re-configuring `netplwiz`, and fixing file permissions in the Tweaker.

## How do I pass through a controller?
To pass through a controller, do as follows:
- Go to the VM settings
- Click "Add"
- Click "USB Host Device"
and then select your desired controller.

## My sound is delayed!
Try using an alternative method of VM sound, such as via [PulseAudio](https://mathiashueber.com/virtual-machine-audio-setup-get-pulse-audio-working/).