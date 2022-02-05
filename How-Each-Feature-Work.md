Here is a quick overview of how the different features of Theme Saver work:

### Saving Slot
The different rice are saved in something called a slot. A slot is nothing but a folder in  `~/.themesaver/Slots` which stores the configs.

### Loading Slot
The program copies the config files into their required places and refreshes the desktop so that the configs are loaded.

### Deleting Slot
Deleting slot just deletes the specific slot folder for the rice.

### Listing Slots
It just prints the formatted output of `os.listdir('~/.themesaver/Slots')` or in bash language `ls ~/.themesaver/Slots`

### Exporting Slot
The program exports a slot in the form of a `.tar.gz` file which can be imported on your other devices using the ThemeSaver app. You may ask why cant you just copy paste the slot ? Well the reason you cant do that it the themes and icons used in the rice may not be present in the other device thats why the program will go through the config files find which themes and icons are being use and stored them in a folder and finall compresses them into a `.tar.gz` file.

### Importing Slot
Importing slot just does the opposite of exporting a slot. It just copies the themes and icons and other stuff and copies the slot so it can be used withe the ThemeSaver app.

### How the config file works ?
The config file is basically a env file which stands for environmetal variables. The app just reads the env file and uses the variables in the app.