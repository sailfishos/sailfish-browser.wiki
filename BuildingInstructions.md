For Emulator (x86) do the following:

* start MerSDK build engine from SailfishOS SDK gui or VirtualBox Manager

* connect to build engine <br>
`ssh -p 2222 -i ~/SailfishOS/vmshare/ssh/private_keys/engine/mersdk mersdk@localhost `

* Add repository from OBS since SDK versions of xulrunner and qtmozembed are too old <br>
`sb2 -t SailfishOS-i486-x86 -m sdk-install -R ssu ar http://repo.merproject.org/obs/nemo:/devel:/mw/latest_i486/ nemo-latest-mw`

* grab source <br>
`git clone https://github.com/sailfishos/sailfish-browser.git sailfish-browser`

* And then build <br>
`cd sailfish-browser` <br>
`mb build -t SailfishOS-i486-x86 rpm/sailfish-browser.spec`

After building rpm packages for i486-x86 are at `~/rpmbuild/RPMS/i586`

For device just replace SailfishOS-i486-x86 with SailfishOS-armv7hl as target definition for adding repository and for building.

After building rpm packages for armv7hl are at `~/rpmbuild/RPMS/armv7hl`