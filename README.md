# Domain Workstation Rebuild

<p>This script works in three separate phases and is automatically started via Task Scheduler at the login of ONLY the specified local admin account. The only user input needed to complete this process is to login to the specified local admin account (x3), input domain credentials, and login to VPN if needed (x2)- everything else is automated. You will need edit the variables in the 'Variables to change' section below for this script to work.

The main advantage of this script is that it stores domain credentials as a secured (AES) string (which are then deleted as part of the final step) and there are loops in place to ensure domain connectivity for the domain join and group policy update if needed (the connectivity loops also test domain credentials and allow you to re-enter them if invalid, pre-domain join). This is done because VPN connection quality can vary depending on network and can sometimes take awhile to connect. Below is a general overview of the domain rebuild and what to expect during each phase of the process:</p><br />

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "wrappingWidth": 450, "nodeSpacing": 40, "rankSpacing": 50}}}%%
flowchart TB
    P1["<b>PHASE 1</b><br>────────────<br>1. Login as local admin<br><br>2. Copy over the 'Domain Rebuild' folder<br><br>3. Start the 'Domain Rebuild' script<br><br>4. Enter domain join credentials<br><br>5. 'Domain Rebuild' folder is moved to root<br><br>6. VPN install<br><br>7. Reboot (1st)"]

    P2["<b>PHASE 2</b><br>────────────<br>1. Login as local admin<br><br>2. Script starts and loops until the VPN is on<br><br>3. Login to the VPN<br><br>4. Script confirms domain connectivity<br><br>5. Script domain joins the computer<br><br>6. Reboot (2nd)"]

    P3["<b>PHASE 3</b><br>────────────<br>1. Domain join completes (~4 min, varies)<br><br>2. Login as local admin<br><br>3. Script starts and loops until the VPN is on<br><br>4. Login to the VPN<br><br>5. Script runs gpupdate to populate computer certificates<br><br>6. Installs the tech stack<br><br>7. Deletes the 'Domain Rebuild' folders<br><br>8. Reboot (3rd)"]

    P1 --> P2 --> P3

    classDef phase fill:#f4f8fc,stroke:#2f6fb2,stroke-width:2px,color:#1a1a1a,padding:20px
    class P1,P2,P3 phase
```

<br />

<h3>Variables to change</h3>
You will need to customize this script to specify the local admin that is being used (because Task Scheduler triggers the script based on the login of that account), configure installs, and set what location the computer is domain joined to:
<br /><br /><br />

<ins>PreDomainRebuild.ps1</ins>
- Set the variable for $LocalAdmin to the local admin account you plan on using (line 5)
- Configure your VPN install for the domain join (lines 25 & 26)

<ins>DomainRebuild.ps1</ins>
- Set the variable for $LocalAdmin to the local admin account you plan on using (line 5)
- Set the variable for domain and OU location you plan on domain joining the computer to (lines 8-11)

<ins>PostDomainRebuild.ps1</ins>
- Configure the installs for your tech stack (lines 28-30)
- Place the files for your installs (.msi/.exe/etc) and configurations in the folder: ~\Domain Rebuild\Resources
- Configure the install for your user-facing VPN (lines 32-35)
<br />

><h3>Important things to know</h3>
>
>- System Drive and Desktop paths are variables and can be used with desktop re-direction/different system drive paths.
>- The ‘Domain Rebuild’ folder must be placed on Desktop of specified local admin unaltered or it will break the script.
>- DO NOT close any of the PowerShell windows that open, doing so will halt the script. Re-login to the specified local admin to restart that phase of the domain rebuild.
>- It is very important that you wait for at least ~4min after logging into local admin post domain join, so you can let domain policies update and apply (depending on your environment). This may cause the computer to become slow and unresponsive after login and it is best to let group policy updates finish before proceeding. Re-login to the specified local admin login if necessary to restart that phase of the domain rebuild.
>- The domain credentials are stored as a AES secure string in "$env:ProgramData\DomainRebuild", that folder is then deleted as part of the final step of Phase 3.
>- Task Scheduler tasks are deleted as the script proceeds to the next phase, each task is named after the script that created it (ex. the PreDomainRebuild task starts DomainRebuild.ps1 after the 1st reboot).
>- Task Scheduler tasks will only start at the login of the specified local admin account, even if the computer is on batteries and tasks are set to the highest run level.
