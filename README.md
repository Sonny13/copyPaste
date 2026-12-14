#Copy / Paste Bodies Utility for Autodesk Fusion 360

This utility allows you to select multiple bodies across multiple components and copy them into a new component.

It is intentionally __NOT__ a parametric copy and the new body has no parents in the document and is independant of the original bodies.

Note the target component __does not__ have to be in the same document.

Also the "clipboard" is persistant and paste will always bring in what ever the last copied body set on your current physical machine.


![copyPaste Cover](./resources/readMeCover.png)

## Usage:
Download zip and unpack in your user folder.
Open Fusion360 Addin manager and press the plus icon -> select load from PC -> select the extracted folder.

Start the addin from the addins menu. 
Under the first tab "Solids" you will now see buttons for copy and paste bodies on the right side.

###Copy Bodies
* Select Copy Bodies.
* You can now select multiple bodies, these can be across multiple components
* Select OK
* The bodies will be save in your ~user/copyPaste/ as step (this might take a few seconds)

###Paste Bodies
* Open target file
* press the Paste Bodies Icon
* after a few seconds the bodies will appear


Note: the copied bodies will all reside within a new base feature in the target component and are not ascociative to the original bodies:


## License
Samples are licensed under the terms of the [MIT License](http://opensource.org/licenses/MIT). Please see the [LICENSE](LICENSE) file for full details.

## Written by

Written by [Patrick Rainsberry](https://twitter.com/prrainsberry) <br /> (Autodesk Fusion 360 Business Development)<br />
Fixed for newer Fusion Versions and modified by Fabian Sonnleitner

See more useful [Fusion 360 Utilities](https://tapnair.github.io/index.html)
