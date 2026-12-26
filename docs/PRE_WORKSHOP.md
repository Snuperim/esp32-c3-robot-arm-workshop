# Pre-Workshop Setup

Do this at home, before the workshop. Allow up to an hour.

Everyone runs the virtual arm in a web browser, using a simulator called **Wokwi**, and installs **Visual Studio Code** and **Git**. You also need a **GitHub** account, because the workshop includes a short version-control part, and an **AI assistant** that your facilitator approves. One or two laptops per group also need **PlatformIO**, which builds the firmware for the real arm. When you finish, you will have run the virtual arm and pushed a branch to your own copy of the project. **Webots**, a 3D simulator, is optional.

At the end of each step there is a **Check**. If a check fails, fix it before you move on, because the next step depends on it.

## Before you begin

- A Windows or Mac laptop that you can install software on. Some installers need an administrator password.
- An internet connection. The simulator runs in your browser.
- A free GitHub account (you create it in Step 4).
- On the laptops that install PlatformIO, about 3 GB of free disk space. The first build downloads the ESP32 toolchain and framework, which together take well over 1 GB once unpacked.

You do not need the physical arm or the ESP32 board for any required step.

## Step 1: Run the virtual arm

1. Open the [workshop project on Wokwi](https://wokwi.com/projects/484511440867438593). You do not need an account.
2. Press the green **Play** button. Wokwi builds the code and starts the simulation. If many people are building at once, you may have to wait.
3. Click inside the black terminal below the circuit. Type `?` and press Enter to see the menu.
4. Type `t` and press Enter. If you cannot see all four servos, make the browser window bigger.

Keep the tab in view while the arm moves, because browsers slow down hidden pages. Running slower than real time is normal.

**Check:** all four virtual servos move.

Take a screenshot of the page showing the menu and send it to your facilitator. That is how they know you are ready.

You can edit the code on the page and press **Play** again. You cannot break the original, but your changes disappear when you reload or close the tab. Copy anything you want to keep into a file.

## Step 2: Install Visual Studio Code

Download it from [code.visualstudio.com](https://code.visualstudio.com/) and install it with the default options.

**Check:** VS Code opens.

## Step 3: Install Git

You will use Git to download the project and save your changes. PlatformIO also uses it to fetch some packages.

- **Windows:** install Git from [git-scm.com](https://git-scm.com/).
- **Mac:** open the Terminal and run `git --version`. If Git is missing, macOS offers to install the command line tools. Accept.

**Check:** in a terminal, `git --version` prints a version number.

## Step 4: Create a GitHub account and set up Git

1. Create a free account at [github.com](https://github.com/) if you do not have one. In **Settings, Emails** you can choose to keep your email address private. GitHub then gives you a no-reply address to use for your commits.
2. In a terminal, tell Git who you are:

```text
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the no-reply address from GitHub if you chose to keep your email private.

**Check:** `git config --global --list` shows your name and email, and you can sign in at github.com.

## Step 5: Get the project

1. Open the project page: [github.com/Snuperim/esp32-c3-robot-arm-workshop](https://github.com/Snuperim/esp32-c3-robot-arm-workshop). Choose **Fork**, then **Create fork**. This makes your own copy, where you are allowed to push changes.
2. In a terminal, clone your copy. Replace `your-username` with your GitHub name:

```text
git clone https://github.com/your-username/esp32-c3-robot-arm-workshop.git
```

If you prefer not to use Git, choose **Code**, then **Download ZIP** on the project page and unzip the file. That is enough to build the firmware, but you will not be able to push your changes.

In VS Code, choose **File, Open Folder** and select the folder that contains `platformio.ini`. Do not open a folder inside it, such as `src`.

**Check:** the Explorer shows `platformio.ini`, `diagram.json`, `wokwi.toml` and a `src` folder at the top level.

## Step 6: Check that you can push to GitHub

Run these commands in the VS Code terminal (Terminal, New Terminal), inside the project folder:

```text
git switch -c my-arm
git commit --allow-empty -m "Start my arm branch"
git push -u origin my-arm
```

The first push should open a browser window to sign in. GitHub does not accept your account password for Git over HTTPS, so use that browser sign-in. If no sign-in appears, another way is the GitHub command line tool: install it and run `gh auth login`. If neither works, tell your facilitator.

**Check:** your fork on github.com lists a branch called `my-arm`.

## Step 7: Choose your AI assistant

Your facilitator will tell you which assistants the workshop allows. Create an account if you need one, because free plans differ between tools. Then read [AI_WORKFLOW.md](AI_WORKFLOW.md) once. It explains how to use an assistant for debugging, for Git and for starting a project, and it lists the rules for this workshop.

**Check:** you can open a chat with your assistant and paste in a short error message. Never paste passwords or tokens.

## For one or two laptops per group

The real arm needs a laptop that can build the firmware and upload it to the board. Agree in your group who will bring one, then do Steps 8 and 9 on it. Everyone else can skip them.

## Step 8: Install PlatformIO

1. In VS Code, open the Extensions view. The shortcut is Ctrl+Shift+X on Windows and Cmd+Shift+X on Mac.
2. Search for `PlatformIO IDE` and install the official extension.
3. Wait until the status bar finishes installing PlatformIO Core. When VS Code asks, reload the window.

**Check:** the PlatformIO icon appears in the left sidebar, and PlatformIO Home opens.

## Step 9: Build the firmware

1. Open the PlatformIO sidebar and go to **Project Tasks, wokwi, General, Build**. You can also run **PlatformIO: Build** from the command palette.
2. Wait. The first build downloads the toolchain and the framework, so it can take several minutes. Later builds take seconds.

**Check:** the terminal ends with `SUCCESS`, and this file exists: `.pio/build/wokwi/firmware.bin`.

## Optional A: Webots (3D simulator)

Webots is not needed for the workshop. It is a bonus for anyone who wants to see the arm in 3D.

1. Download Webots R2025a from [cyberbotics.com](https://cyberbotics.com/) and install it. The project was built with that version, and other versions are untested.
2. **Windows:** in VS Code, run **Terminal, Run Task, Webots: Open robot arm**. The installation guide in [SETUP_GUIDE.md](SETUP_GUIDE.md) lists the path the launcher expects.
3. **Mac:** the launcher script is Windows only. Open the Webots app, choose **File, Open World**, and select `webots/worlds/robot_arm.wbt` from the project folder.
4. Start the simulation, click the 3D view, and press `P`.

If Webots reports a problem with Python, look for the Python command in Webots Preferences. The Webots documentation explains this for your version.

**Check:** the grey arm appears, and `P` makes it move.

## Optional B: The ESP32-C3 board

Only do this if you already have the board. Do not connect any servo.

1. Plug the board into your computer with a USB cable.
2. In PlatformIO, open **PIO Home, Devices**.

**Check:** a serial port appears when you plug the board in and disappears when you unplug it.

If no port appears, the board's USB-to-serial chip may need a driver. Many boards use a CP210x or CH340 chip. Look up the chip name printed on the board and install its driver.

## Windows and Mac

Steps 1 to 9 are the same on both systems. Only the shortcut keys differ. This project has been tested on Windows only. If a step behaves differently on your Mac, write down what you saw and tell your facilitator.

## If something goes wrong

| What you see | What to try |
| --- | --- |
| PlatformIO cannot install packages from the VS Code terminal | Run the same command from a system terminal, then return to VS Code. |
| The first build fails with a download or connection error | Check your internet connection. On a school or company network, set the proxy in VS Code and try again. |
| Wokwi says the build is waiting or the servers are busy | Wait a minute and press **Play** again. |
| Wokwi shows **Build failed!** | Read the first error line. It gives the line number. If you cannot find the mistake, reload the page to get the original code back. |
| The virtual arm moves very slowly | Bring the Wokwi tab to the front and keep it visible. |
| Webots shows a blank 3D view on Windows | See the Webots problems section in [SETUP_GUIDE.md](SETUP_GUIDE.md). |

More fixes are in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## You are ready when

- [ ] Typing `t` in the Wokwi terminal moves four virtual servos.
- [ ] You sent your facilitator the screenshot.
- [ ] VS Code and Git are installed.
- [ ] You have a GitHub account, and Git knows your name and email.
- [ ] The project folder is open in VS Code.
- [ ] Your fork on GitHub shows the `my-arm` branch.
- [ ] You have chosen your AI assistant and read the AI guide.
- [ ] Your group has one or two laptops with PlatformIO, and the build on them ends in `SUCCESS`.

Then continue with the [Workshop Guide](WORKSHOP_GUIDE.md).
