To add Momentum to your system path do the following on your Veeam server.

From explorer right click on "This PC" or "Computer" and select `properties` from the context menu.

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen5.PNG)

From the properties page click "Advanced system settings" on the left side of the window.

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen6.PNG)

Click the "Advanced" tab and then click "Environment Variables" from the small "System Properties" window that opened.

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen7.PNG)

Within the "Environment Variables" window find the "Path" variable under the "System variables" section. Click edit while the system path variable is selected.

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen8.PNG)

While in the edit window click "New" to add a new entry. Add the following line: `C:\Program Files\Momentum\`

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen10.PNG)

To finish up, click "Ok" on every window that you opened in each previous step.

Test that Momentum is in your System Path by opening a command prompt, and running the `momentum --help` command.

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen11.PNG)

Now that Momentum is in your System Path, you can run the binary from the command-line without being in `C:\Program Files\Momentum\`.

---

## Moving On

The next step is to connect Momentum to a Veeam Backup or Backup Copy job. Click here to [connect Momentum to Veeam](https://github.com/MelonSmasher/Momentum/wiki/Veeam-Job-Configuration).
