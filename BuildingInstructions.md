# Using [Sailfish OS Application SDK](https://sailfishos.org/wiki/Application_SDK) for building

## Building for arm (device):

1. grab source (replace user_name with your user name) <br>
`# Following path is an example path and used throughout the build instructions.`<br>
`mkdir -p /home/<user_name>/workspace/sailfishos`<br>
`cd /home/<user_name>/workspace/sailfishos`<br>
`git clone https://github.com/sailfishos/sailfish-browser.git sailfish-browser`

2. start MerSDK build engine from SailfishOS SDK or VirtualBox Manager

3. connect to build engine <br>
`ssh -p 2222 -i ~/SailfishOS/vmshare/ssh/private_keys/engine/mersdk mersdk@localhost `

4. Add 'apps' repository that provides needed middleware libraries; qtmozembed-qt5, embedlite-components-qt5, and xulrunner-qt5 <br>
`sb2 -t SailfishOS-armv7hl -m sdk-install -R ssu ar apps`<br>
`sb2 -t SailfishOS-armv7hl -m sdk-install -R zypper ref`

5. And then build <br>
`cd /home/mersdk/share/workspace/sailfishos/sailfish-browser` <br>
`mb2 -t SailfishOS-armv7hl -s rpm/sailfish-browser.spec build`

After building rpm packages for armv7hl are at `/home/<user_name>/workspace/sailfishos/sailfish-browser/RPMS`.

# Deploy to device:

1. Copy rpm packages to device<br>
`scp /home/<user_name>/workspace/sailfishos/sailfish-browser/RPMS/* nemo@<device-ip>:`

2. SSH to device
`ssh nemo@<device-ip>`

3. Install your Sailfish Browser build (will install also dependencies)<br>
`pkcon install zypper` <br>
`cd /home/nemo` <br>
`zypper in sailfish-browser-*`

Please familiarize yourself with [Sailfish OS Application SDK](https://sailfishos.org/wiki/Application_SDK). See also [Sailfish OS Application SDK FAQ](https://sailfishos.org/wiki/Application_SDK_FAQ).