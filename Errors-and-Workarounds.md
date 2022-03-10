#### the term node is not recognized as the name of a cmdlet
- https://www.google.com/search?q=the+term+node+is+not+recognized+as+the+name+of+a+cmdlet
    - https://stackoverflow.com/questions/30318628/the-term-node-is-not-recognized-in-powershell
        - **https://stackoverflow.com/a/69938743/4797855**


`C:\Program Files\nodejs`
`C:\Program Files\nodejs\node_modules\npm\bin`

1. Search environment variable.
1. Add the above paths into the Environment variables ~(both user variable path and system variable path)~.
1. Restart VSCode.
1. Open a new terminal in VSCode
1. rRun node --version output should equal v16.13.0
****

In the event you get some error like "Cannot run this file because it isn't digitally signed" or "Running scripts is disabled on your system", open Powershell and right click and click on "Run as Administrator".

Then paste this command and press enter: Set-ExecutionPolicy Unrestricted
Afterwards open a new VSCode Terminal and try again.

If that doesn't work, try using this command instead and repeat steps above:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
If all that doesn't work, use the same command as above, but paste it directly into VSCode Terminal. Then try again.