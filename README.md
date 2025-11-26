

### Building from source on RHEL

#### system dependencies - possibly incomplete

    sudo dnf install qt6-qt5compat-devel qt6-help-devel qt6-qttools-libs-help qt6-qtsvg-devel qt6-default qt6-qttools-devel qt6-qtbase-private-devel

#### clone / build

    git clone --recursive https://gitlab.kitware.com/paraview/paraview pv --depth 10 --shallow-submodules --recursive
    cd pv; mkdir build; cd build
    cmake .. -DCMAKE_CXX_FLAGS="-DNDEBUG -g0 -O3 -march=native -mtune=native "  -DCMAKE_BUILD_TYPE=Release -G Ninja ..
    ninja 
    
