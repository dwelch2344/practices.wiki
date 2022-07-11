Some scraps from getting started...
```
volta install node@14.17 # note this is what changes often

LOCATION=$(volta which node)
LOCATION=$(dirname $LOCATION)
LOCATION=$(dirname $LOCATION)
export PATH="$LOCATION/bin:$PATH"
export LDFLAGS="-L$LOCATION/lib"
export CPPFLAGS="-I/usr/local/opt/node@14/include"

# If you're on Arm64 Mac, probably need to run this
# env /usr/bin/arch -arm64 /bin/bash --login

npx ignite-cli new IgnitePlayground


# Make sure to deactive "automatically manage profiles"
# run `fastlane match` and then `fastlane build` in ios
```