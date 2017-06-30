# Upgrading RITA
Upgrading RITA requires pulling down the latest release from the `master` branch, and updating the RITA configuration file. 

Run the following commands to upgrade RITA.
```
cd $GOPATH/src/github.com/ocmdev/rita
git checkout master
git pull origin master
make install
cp etc/rita.yaml ~/.rita/config.yaml -b
#Your old configuration file will be located at ~/.rita/config.yaml~
#Edit the new configuration file to match the options present in your previous configuration file
```

# Possible Issues
A name conflict occurred in our dependencies around the release of `v1.0.0-alpha2`.
Particularly, the `logrus` package was referred to as both `Sirupsen/logrus` and `sirupsen/logrus`.

To fix these issues run the following commands
```
rm -rf $GOPATH/src/github.com/*irupsen/logrus
rm -rf $GOPATH/src/github.com/*/mgorus
rm -rf $GOPATH/src/github.com/*/lfshook
```