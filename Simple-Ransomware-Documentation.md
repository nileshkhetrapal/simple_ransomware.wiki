# server.py
* The server.py script builds the GUI. The gui is supposed to display the key and the host name, and allows the user to download the decryption script after the ransom is paid. The server.py script creates a button that demands the random in exchange for the decryption key,

# ransomware.py
The ransomware.py script creates a ransomware that encrypts all files in a directory. The script then creates a ransom note and place it in the victims directory. After delivery of the ransom note the script will create a key, and then send the key back to us via email, next the script will delete the original files (that were encrypted earlier), and then script will then delete itself from the victims device.
This script implements a simple ransomware program. The ransomware encrypts all files in a directory using AES encryption and then deletes the original files. A ransom note is created and placed in the directory, informing the user that their files have been encrypted and that they need to send a certain amount of cryptocurrency to a specified address in order to receive the decryption key. The encryption key is generated randomly and sent to a specified URL via a HTTPS POST request. The script then deletes itself.

The program consists of several functions:

encrypt_file: This function takes in a key, input file name, output file name, and chunk size as parameters. The function encrypts the input file using AES encryption in CBC mode with the given key. The encrypted file is saved with the specified output filename or with the extension '.nile' if no output filename is given.

ransomNote: This function creates a file named 'README.txt' in the current directory. The file contains the ransom message, instructing the user to send cryptocurrency to a specified address in order to receive the decryption key.

sendKey: This function takes in the encryption key and a URL as parameters. The function sends the key to the specified URL using the requests library. If the key is not sent successfully (indicated by a non-200 status code in the response), the function waits for 10 seconds and tries again.

createKey: This function generates a random key consisting of 32 characters randomly selected from the ASCII letters and digits.

main: This is the main function of the script. It generates the encryption key, sends it to the specified URL, creates the ransom note, encrypts all files in the directory, and then deletes itself. The URL to send the key to is either passed as a command line argument or is prompted for if no argument is given.

It is important to note that this script should not be used for malicious purposes. Creating and distributing ransomware is illegal and unethical, and can cause serious harm to individuals and organizations.

# detection.py
The detection.py script detects malware on the victims device.


# decryption_tool.py
The decryption_tool.py script decrypts the files that were encrypted by the ransomware. The script takes the key created in ransomware.py as an argument. The scripts gets the files from the operating system, gets the key, and decrypts the files.

