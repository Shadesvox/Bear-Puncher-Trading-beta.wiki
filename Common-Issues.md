### Windows

- When Bearpuncher.exe is started a black window pops up and immediately closes
  - Right-Click Bearpuncher.exe and 'Run as Administrator'

- I tried running as administrator and it's still closing!
  - In your Bearpuncher folder open up bearpuncher.log with Notepad++. It will list any errors that are causing an issue.
The most common causes are an invalid license, and incorrect API key/secret

- I'm getting an error when I run bearpuncher
  - Before doing anything else go into your bearpuncher folder and then into the 'setup' folder. Double click the 
 vc_redist_installer. Accept the terms when they pop up and allow it to install. When it is finished run bearpuncher.exe 
 again.

### Linux
- When I try and ./bearpuncher to run nothing happens or I receive a 'No such file' error.
  - In terminal type 'chmod +x bearpuncher' and then try to ./bearpuncher again

We have seen few errors running on Linux. Please check bearpuncher.log for license key/api key errors if it's crashing. If any other errors occur please send your Bearpuncher.log to support@bearpunchertrading.com or ask support in our Discord.

