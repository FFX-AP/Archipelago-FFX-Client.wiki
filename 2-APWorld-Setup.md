_Note: This has a standard custom APWorld setup. If you’re already experienced with Archipelago, you can skip straight to [Game Setup](https://github.com/FFX-AP/Archipelago-FFX-Client/wiki/3.-Mod-Setup)_

_If you don’t know how to set Archipelago up, check out the [setup guide from the official site](https://archipelago.gg/tutorial/Archipelago/setup_en), and particularly the [hosting section](https://archipelago.gg/tutorial/Archipelago/setup_en#hosting-an-archipelago-server) to learn how to host an Archipelago server._

**Please have download/installed all items listed in the [Required Software](https://github.com/FFX-AP/Archipelago-FFX-Client/wiki/1.-Required-Software) section**

***

1. Ensure your version of Archipelago is version **0.6.5** or higher. The latest release is version **0.6.6**.
2. Download the `ffx.apworld` from the #releases forum, and then Double Click on the `ffx.apworld` file.
   - Alternatively, you can drag the file to `C:\ProgramData\Archipelago\custom_worlds`.
<br> Either will install the custom world on Archipelago.
   - Download the one in the FFX Major Releases thread for the most stable experience.
3. Create a YAML file; which is a file containing your settings. You can do so via the Options Creator, or by editing a Template.
   1. Use the Options Creator available in the Archipelago Launcher
<br><img width="632" height="91" alt="1" src="https://github.com/user-attachments/assets/2e7f7400-678e-402e-94f1-578477a9ef12" />
      1. Scroll down and select Final Fantasy X
      2. Go through the options and customize them to your liking
      3. Type the name you’d like to use for your slot, and click Export Options
      4. The generated YAML should be generated into `C:\ProgramData\Archipelago\Players`.
   2. OR, Generate a template YAML via the Archipelago Launcher, or download a template YAML from the Discord server.
<br><img width="631" height="91" alt="2" src="https://github.com/user-attachments/assets/c62c9960-4202-4f04-a49d-7c5645cdcdb2" />
      1. If you generate a YAML via the Archipelago Launcher, you will find it in `C:\ProgramData\Archipelago\Players\Templates`
      2. Open the YAML file and change the player name and save changes as <PlayerName>.yaml and save this in `C:\ProgramData\Archipelago\Players`, or wherever your archipelago installation is. (Example: Peepen.yaml)
<br><img width="821" height="100" alt="3" src="https://github.com/user-attachments/assets/31a94593-ca46-4805-9bc9-dc7f2fe7b13e" />
      3. Adjust the settings of the YAML to your liking. 
<br>Within a setting, options are given weights, which is the likelihood for it to be chosen. In this example, “none” has a 50/100 chance to be chosen for the goal requirement. Set the other options to 0 for a 50/50 chance.
<br><img width="600" height="100" alt="4" src="https://github.com/user-attachments/assets/636eb5ff-c120-47ba-83d5-725a85562e6c" />
<br>Check out Archipelago’s [Advanced YAML Guide](https://archipelago.gg/tutorial/Archipelago/advanced_settings_en) for more information on editing YAMLs.
4. To _create_ a seed, open the Archipelago Launcher and press “Generate” to create a multiworld using all of the YAMLs within `C:\ProgramData\Archipelago\Players`.
<br>The output file is located in `C:\ProgramData\Archipelago\output`
<br><img width="500" height="150" alt="5" src="https://github.com/user-attachments/assets/1a1b9170-0de6-4952-9452-828f2633033a" />
5. To host a seed, open the Archipelago Launcher and press “Host”, then select the generated world file in the output folder to start the server.
<br><img width="500" height="150" alt="6" src="https://github.com/user-attachments/assets/8aa1bf98-6903-42b9-a19d-9268e3c06400" />
<br>You can connect to this local server by connecting the client to `localhost`.
<br> Hosting can also be done [via the Archipelago website](https://archipelago.gg/uploads) by uploading the generated seed ZIP.
6. Refer to [Game Setup](https://github.com/FFX-AP/Archipelago-FFX-Client/wiki/3.-Mod-Setup), or resume at step #6 if you went there first.