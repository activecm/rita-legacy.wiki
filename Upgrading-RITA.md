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