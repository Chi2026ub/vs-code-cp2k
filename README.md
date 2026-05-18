# 1. 安装依赖
sudo apt install gcc g++ gfortran make cmake git
# 2. 下载源码
git clone --recursive https://github.com/cp2k/cp2k.git
# 3. 编译依赖库
cd cp2k/tools/toolchain && ./install_cp2k_toolchain.sh --install-all
# 4. 编译CP2K
cd ../.. && source /opt/cp2k_toolchain/install/setup && make -j ARCH=local VERSION=ssmp
# 5. 测试验证
make -j ARCH=local VERSION=ssmp test
