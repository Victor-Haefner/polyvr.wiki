## Setup your system

sudo apt install libfuse2

https://github.com/AppImage/AppImageKit

env ARCH=x86_64 bash ci/build.sh

## pack everything

./pack_app2.sh

## Build app image

appimagetool -n packages/AppDir