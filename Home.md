# Linux 3.0 kernel build steps

## Install toolchain
```
# Install arm-2009q3 toolchain
sudo apt-get install lsb-core

# Unzip arm-2009q3.tar.bz2 into /usr/local/arm/
tar xjvf arm-2009q3.tar.bz2
sudo chown root:root arm-2009q3 -R
sudo mkdir -p /usr/local/arm
sudo mv arm-2009q3 /usr/local/arm/
```
```
# Install libncurse5-dev
sudo apt-get install libncurse5-dev
```

## Build Linux kernel with selected toolchain
```
# Create .config file
cd iTop4412_Kernel_3.0
cp config_for_android_scp .config
make ARCH=arm menuconfig
```

```
# Select toolchain using bash env
PATH="/usr/local/arm/arm-2009q3/bin:$PATH" \
CROSS_COMPILE=arm-none-linux-gnueabi- \
ARCH=arm \
make zImage
```

## 修改内核配置, 添加 WiFi 驱动模块相应的内容后重新编译内核
```
# Clean up
make mrproper
# Create .config file with WiFi and bluetooth
cp config_for_android_scp_wifi\&Bluetooth .config
make ARCH=arm menuconfig

# Select toolchain using bash env
PATH="/usr/local/arm/arm-2009q3/bin:$PATH" \
CROSS_COMPILE=arm-none-linux-gnueabi- \
ARCH=arm \
make zImage modules
```