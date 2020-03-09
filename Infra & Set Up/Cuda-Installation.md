## Commands

Follow instructions from https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ubuntu-installation . Summary of useful commands below:

- Download CUDA Toolkit from https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal in ~/Softwares/Nvidia folder (you can choose another folder name if you wish).

- Execute:

  ```bash
  sudo apt-get install linux-headers-$(uname -r)
  cd ~/Softwares/Nvidia # Don't forget to change folder name if used a different one
  sudo dpkg -i cuda-repo-ubuntu1604-10-1-local-10.1.105-418.39_1.0-1_amd64.deb
  sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
  sudo apt-get update
  sudo apt-get install cuda
  ```

- Post-Install instructions:

  Add this to .bashrc:

  ```bash
  export PATH=/usr/local/cuda-10.1/bin:/usr/local/cuda-10.1/NsightCompute-2019.1${PATH:+:${PATH}}
  export LD_LIBRARY_PATH=/usr/local/cuda-10.1/lib64\${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  ```

Execute:

```bash
sudo systemctl enable nvidia-persistenced
```
- Reboot

- Post-Reboot:

Check if nvidia-persistenced daemon is running:

```bash
systemctl status nvidia-persistenced
```

Install and try CUDA samples:

```bash
cuda-install-samples-10.1.sh ~/Softwares/Nvidia
cat /proc/driver/nvidia/version
nvcc -V
cd ~/Softwares/Nvidia/NVIDIA_CUDA-10.1_Samples
make
cd bin/x86_64/linux/release
./deviceQuery
./bandwidthTest
```

- Optional step, install third parety libraires to be able to run all examples:

```bash
sudo apt-get install g++ freeglut3-dev build-essential libx11-dev \
    libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev
```

## Installation feedback if everything's ok

```
update-alternatives: using /usr/lib/nvidia-418/ld.so.conf to provide /etc/ld.so.conf.d/x86_64-linux-gnu_GL.conf (x86_64-linux-gnu_gl_conf) in auto mode
update-alternatives: warning: skip creation of /usr/share/grub-gfxpayload-lists/blacklist/10_proprietary-graphics-drivers because associated file /usr/share/nvidia-418/nvidia-418.grub-gfxpayload (of link group x86_64-linux-gnu_gl_conf) doesn't exist
update-alternatives: using /usr/lib/nvidia-418/ld.so.conf to provide /etc/ld.so.conf.d/x86_64-linux-gnu_EGL.conf (x86_64-linux-gnu_egl_conf) in auto mode
update-alternatives: using /usr/lib/nvidia-418/alt_ld.so.conf to provide /etc/ld.so.conf.d/i386-linux-gnu_GL.conf (i386-linux-gnu_gl_conf) in auto mode
update-alternatives: using /usr/lib/nvidia-418/alt_ld.so.conf to provide /etc/ld.so.conf.d/i386-linux-gnu_EGL.conf (i386-linux-gnu_egl_conf) in auto mode
update-alternatives: using /usr/share/nvidia-418/glamor.conf to provide /usr/share/X11/xorg.conf.d/glamoregl.conf (glamor_conf) in auto mode
update-initramfs: deferring update (trigger activated)

A modprobe blacklist file has been created at /etc/modprobe.d to prevent Nouveau from loading. This can be reverted by deleting /etc/modprobe.d/nvidia-graphics-drivers.conf.
A new initrd image has also been created. To revert, please replace /boot/initrd-4.15.0-46-generic with /boot/initrd-$(uname -r)-backup.

*****************************************************************************
*** Reboot your computer and verify that the NVIDIA graphics driver can   ***
*** be loaded.                                                            ***
*****************************************************************************

INFO:Enable nvidia-418
DEBUG:Parsing /usr/share/ubuntu-drivers-common/quirks/put_your_quirks_here
DEBUG:Parsing /usr/share/ubuntu-drivers-common/quirks/dell_latitude
DEBUG:Parsing /usr/share/ubuntu-drivers-common/quirks/lenovo_thinkpad
Adding system user `nvidia-persistenced' (UID 121) ...
Adding new group `nvidia-persistenced' (GID 129) ...
Adding new user `nvidia-persistenced' (UID 121) with group `nvidia-persistenced' ...
Not creating home directory `/'.
Loading new nvidia-418-418.39 DKMS files...
First Installation: checking all kernels...
Building only for 4.15.0-46-generic
Building for architecture x86_64
Building initial module for 4.15.0-46-generic
Secure Boot not enabled on this system.
Done.

nvidia_418:
Running module version sanity check.
 - Original module
   - No original module exists within this kernel
 - Installation
   - Installing to /lib/modules/4.15.0-46-generic/updates/dkms/

nvidia_418_modeset.ko:
Running module version sanity check.
 - Original module
   - No original module exists within this kernel
 - Installation
   - Installing to /lib/modules/4.15.0-46-generic/updates/dkms/

nvidia_418_drm.ko:
Running module version sanity check.
 - Original module
   - No original module exists within this kernel
 - Installation
   - Installing to /lib/modules/4.15.0-46-generic/updates/dkms/

nvidia_418_uvm.ko:
Running module version sanity check.
 - Original module
   - No original module exists within this kernel
 - Installation
   - Installing to /lib/modules/4.15.0-46-generic/updates/dkms/

depmod....

DKMS: install completed.
Setting up nvidia-418-dev (418.39-0ubuntu1) ...
Setting up libcuda1-418 (418.39-0ubuntu1) ...
Setting up nvidia-opencl-icd-418 (418.39-0ubuntu1) ...
Setting up nvidia-modprobe (418.39-0ubuntu1) ...
Setting up nvidia-settings (418.39-0ubuntu1) ...
Setting up cuda-drivers (418.39-1) ...
Setting up cuda-libraries-10-1 (10.1.105-1) ...
Setting up cuda-runtime-10-1 (10.1.105-1) ...
Setting up cuda-demo-suite-10-1 (10.1.105-1) ...
Setting up cuda-10-1 (10.1.105-1) ...
Setting up cuda (10.1.105-1) ...
Processing triggers for libc-bin (2.23-0ubuntu11) ...
Processing triggers for initramfs-tools (0.122ubuntu8.14) ...
update-initramfs: Generating /boot/initrd.img-4.15.0-46-generic
W: Possible missing firmware /lib/firmware/i915/kbl_guc_ver9_14.bin for module i915
W: Possible missing firmware /lib/firmware/i915/bxt_guc_ver8_7.bin for module i915
```
