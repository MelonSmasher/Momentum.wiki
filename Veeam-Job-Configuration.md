From the Veeam Backup and Replication console create or edit a job. From the "storage" section click on "Advanced".

In the "Advanced Settings" window add the following line as the post job script:

`Powershell.exe -ExecutionPolicy Bypass -File "C:\Program Files\Momentum\Momentum-Launcher.ps1"`

![](https://raw.githubusercontent.com/MelonSmasher/Momentum/master/assets/img/screens/screen14.png)

Optionally click "Save As Default" to automatically add this script to each new Job. Then click "Ok" to save the setting.

Repeat this for any existing jobs that should be connected to Momentum.

---

## Moving On

The next step is to configure a service with Momentum. Check out the [Services page](https://github.com/MelonSmasher/Momentum/wiki/Services) for a list of services and instructions.

 