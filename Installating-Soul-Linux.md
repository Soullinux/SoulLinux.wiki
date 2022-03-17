This page has all the information you need to know about the Soul Linux command line installer. We highly encourage you to follow the steps given here to get a clean installation. This page gives you detailed information on every step in the installer. Please do use the GUI installer given in the iso as it is a much more user-friendly installation. However, if you don't find what you want in the graphical installer you can always use the CLI one instead. This page is written and maintained by the Soul Linux development team. Please do note that we use a modified edition of the Calamaries installer as our Graphical installer. The Soul Linux Command Linux installer has been developed by the Soul Dev team. If you face any problems during the installation please do report them in the issues section at (https://gitlab.com/vm.opensource/soul-linux/-/issuses)
We hope you enjoy using Soul Linux as much as we did making it. Please do contribute code as it helps us a lot.

# First steps
The installer is going to take care of the first steps of the installation. Such as setting and configuring timedatectl and other pre-installation-related scripts which need to be run in order to run the installer successfully. The pre-installation scripts are responsible for cleaning up the things which are not required during the installation process. It is recommended not to stop the scripts from running as this might lead to errors during the process. You can also see the scripts in the source code repository. All the components of the installer including the installer itself are open-source, so feel free to contribute code and also make forks of it whenever you want. These scripts run as soon as you launch the installer so you don't have to worry about running them manually yourself. These scripts will also remove old synced repositories and update them, according to the base distro of Soul Linux you are using.

# Choosing the right keyboard Language
This is the first step of the installation and is also one of the most important ones. If you mess up this step then you might not be able to use your keyboard in the language you desired. The keyboard language is responsible for outputting the letter which you have input via the keyboard on your system. For example, if you chose german the keyboard you are using should have german keys and not English ones. With that sorted out, let's see the available keyboard languages. Here is the list of the languages supported by the Soul Linux installer.
 * English
 * German
 * French
 * Spanish
 * Hindi
 * Sanskrit
 * Urdu
 * Malyalam
 * Tamil
 * Telugu
 * Odia
 * Russian
 * Japanese
 * Chinese
 * Monoglian
 * Zulu
 * Hungarian 

If you don't find your desired language in the list given above please email us at devteam@soullinux.org, we will soon try to add the language you want. We have given this feature to support multi-lingual keyboards. Please note that the language you have chosen during this step is going to be used in the system after the installation has been completed, it will not be used in the installer.

# Configuring and Setting up the system clock
This part of the installer requires you to configure the clock and choose your timezone. Some examples of timezones are GMT, IST, etc. This is not a step that is too important but could be useful. This part is also optional bit complicated if you are not using the installer. The installer makes this process a walk in the park, you just need to select your continent and a city, state, or district closet to the place you are currently situated at. The installer will do the rest of the job running a config script, which is also open source. If you are using the GUI installer you will be presented with a world map from where you can choose your location. The world map should look like this:
![image](https://user-images.githubusercontent.com/101781981/158743249-1bee1550-05de-4994-b481-c4c0c75b8ef5.png)

We recommend using the GUI installer if you are a beginner or someone with less experience with Linux, as the GUI installer is easy to use and it is also straightforward forward which is suitable for newbies. The timezone you choose here will be used in the system clock once the installation has finished and you have rebooted in your new installation of Soul Linux. You can skip this process if you want to as this is not too important and is needed only if you want to use the system clock given in Soul Linux. The timezone is stored in the /etc/localtime file and can be edited whenever you want after the installation. In order to do this, you will need to know the location of the timezone where you fall into, for Example, Africa/Kampa; Asia/Kolkata, etc. You can look up this on the internet.

# Choosing an editor for the installation
This step requires you to choose an editor of your choice to edit some files during the installation if you want to edit them. These files include sysctl.conf, sudoers, .bashrc, etc. The installer will give a choice of four editors. These editors are vi, vim, nano, and uemacs.

 - vi
   vi is a screen-oriented text editor originally created for the Unix 
   operating system. The portable subset of the behavior of vi and programs 
   based on it, and the ex-editor language supported within these programs, 
   is described by the Single Unix Specification and POSIX.

 - vim
   Vim is a free and open-source, screen-based text editor program. It is an 
   improved clone of Bill Joy's vi. Vim's author, Bram Moolenaar, derived 
   Vim from a port of the Stevie editor for Amiga and released a version to 
   the public in 1991.
   Source code: https://github.com/vim/vim
   
![image](https://user-images.githubusercontent.com/101781981/158743400-020d1c13-1632-4f42-97cf-6c015bea4a84.png)

 - nano
   GNU nano is a text editor for Unix-like computing systems or operating 
   environments using a command-line interface. It emulates the Pico text 
   editor, part of the Pine email client, and also provides additional 
   functionality. Unlike Pico, nano is licensed under the GNU General Public 
   License.
   Source code: https://www.nano-editor.org/git.php
   ![image](uploads/045a09e98b2f32601d0661fa2de528bd/image.png)
 - uemacs
   Uemacs is a custom version of micromacs made by Linus Torvalds, for his 
   needs. The editor is free open source and can be found at:
   https://github.com/torvalds/uemacs