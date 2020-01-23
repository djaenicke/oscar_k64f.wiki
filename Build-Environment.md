### Introduction
The k64f_robo_car has been developed using the mbed-cli and the GNU Arm Embedded Toolchain.

Tested Version: 9-2019-q4-major

### Mbed CLI
The following installation details are written for a Linux installation.

1. Complete steps 1 and 2 from the manual installation details here: https://os.mbed.com/docs/mbed-os/v5.15/tools/manual-installation.html

2. Download the GNU ARM Embedded Toolchain tarball from: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads

3. Unpack the tarball to the install directory like this:
`$ cd $install_dir && tar xjf gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2`

4. Configure the GCC Arm Embedded Compiler location using: `$ mbed config -G GCC_ARM_PATH install_dir/gcc-arm-none-eabi-9-2019-q4-major/bin`

### Testing the Build
1. Import the mbed program from Github using `$ mbed import https://github.com/djaenicke/k64f_robo_car.git`
2. Copy the mbed_app_template.json file at the root of the cloned repository and name it mbed_app.json
