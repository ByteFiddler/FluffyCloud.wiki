This was a bit hacky ...
OS: Debian in VirtualBox

See
https://eclipse.github.io/kura/dev/kura-setup.html#oomph-installer
and use the 'Oomph installer' with these modifications.

* On the last page of the eclipse-installer: Uncheck the box "Start Eclipse when done" (something like that).

The installer generated ~/kura/iot-kura-develop, modify it with:

`cd ~/kura/iot-kura-develop`

`KURAPATH=$PWD`


`# git clone before eclipse does it on startup`

`mkdir $KURAPATH/git`

`cd $KURAPATH/git`

`git clone https://github.com/eclipse/kura.git`


`# create ../kura/target-definition/equinox_3.12.50 with this`

`cd $KURAPATH/git/kura/target-platform`

`mvn -B -Dmaven.test.skip=true clean install`


`# replace 'file:///' with 'file:////' in pom.xml`

`cd $KURAPATH/git/kura/kura`

`sed -i 's#file:////#\0/#g' pom.xml`


`# create symlinks for kura/emulator in kura/kura`

`# kura in eclipse will search for stuff there`

`cd $KURAPATH/git/kura/kura`

`for f in emulator/org.eclipse.kura.emulator*; do  ln -s $f .; done`


`# move and symlink workspace`

`# kura in eclipse will search for stuff in ${work_dir}/org.*`

`cd $KURAPATH`

`mv ws/.metadata $KURAPATH/git/kura/kura`

`rmdir ws`

`ln -s git/kura/kura ./ws`