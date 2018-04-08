pour tester l'output d'une carte de son


`aplay -L ` permet de sortir le nom des carte en format speaker test compatible

`speaker-test -c 2 -D sysdefault:CARD=CODEC ` permet de tester carte usb


/boot/config.txt 
```
dtparam=audio=on
audio_pwm_mode=2
gpu_mem=128
disable_overscan=1
disable_audio_dither
```

/boot/commandline.txt
```
root=/dev/mmcblk0p2 rw rootwait console=ttyAMA0,115200 console=tty1 selinux=0 plymouth.enable=0 smsc95xx.turbo_mode=N dwc_otg.lpm_enable=0 kgdboc=ttyAMA0,115200 elevator=noop dwc_otg.fiq_fsm_mask=0x5 
```