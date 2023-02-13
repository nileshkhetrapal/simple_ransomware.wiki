# server.py
* The server.py script builds the GUI. The gui is supposed to display the key and the host name, and allows the user to download the decryption script after the ransom is paid.

# ransomware.py
The ransomware.py script creates a ransomware that encrypts all files in a directory. The script then creates a ransom note and place it in the victims directory. After delivery of the ransom note the script will create a key, and then send the key back to us via email, next the script will delete the original files (that were encrypted earlier), and then script will then delete itself from the victims device.

# detection.py
The detection.py script detects malware on the victims device.


# decryption_tool.py
The decryption_tool.py script decrypts the files that were encrypted by the ransomware. The script takes the key created in ransomware.py as an argument.

