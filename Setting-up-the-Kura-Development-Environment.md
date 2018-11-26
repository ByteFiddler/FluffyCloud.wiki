# Install Eclipse for Java EE Developers
Example installation folder: ~/kura/eclipse

# Install Kura workspace
Download the Kura user workspace from:
[https://www.eclipse.org/kura/downloads.php](https://www.eclipse.org/kura/downloads.php)

In Eclipse: File -> Import -> General -> Existing Projects into Workspace
Choose 'archive file' and the downloaded zip file with the Kura user workspace.
Deselect all projects except:
* org.eclipse.kura.emulator
* target-definition

# Configure Eclipse
1. In project 'target-definition' open file 'kura-equinox_3.12.50.target' (version may differ) and click 'Set as target platform'.
1. In project 'org.eclipse.kura.emulator', open the file 'src/main/resources/kura.properties'. Uncomment the line with 'kura.primary.network.interface=eth0' and replace 'eth0' with the name of your network interface.

# Additional projects
Anything else is optional, these sub-projects from [https://github.com/eclipse/kura](https://github.com/eclipse/kura) provide a good start to writing drivers:
* DummyDriver: kura/kura/examples/org.eclipse.kura.wire.devel.component.provider/
* GPIODriver: kura/kura/org.eclipse.kura.driver.gpio.provider/