Because browser has dependencies for newer version of Silica and theme than we have in SDK repositories. You can force install the package with:<br>
 `rpm -i *.rpm --nodeps --force`

In addition in browser.qml you need to comment out line that starts:<br>
 `_defaultPageOrientations`<br>
This is because that property is not yet available in emulator's Silica.
