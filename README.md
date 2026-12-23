# MIMOS-Tools

MIMOS-Tools is a toolchain for modeling, simulating, verifying, analyzing, and generating code for embedded systems.

- **Website and case studies:** <https://uu-mimos.github.io>
- **User manual:** [`Software_manual.pdf`](Software_manual.pdf)

---

## Download

The tool and the example projects are on the [**Releases page**](https://github.com/uu-mimos/MIMOS-Tools/releases). Open the latest release, expand **Assets**, and download the package for your system and **`projects.zip`**.

| System | File | Start |
|---|---|---|
| Windows 10 or 11, 64 bit | **`MIMOS-Tools-Windows.zip`** | Double-click `MIMOS\MIMOS.exe` |
| macOS 15 or newer, Apple silicon | **`MIMOS-Tools-macOS.zip`** | Open `MIMOS.app` |
| Ubuntu 22.04 or newer, 64 bit | **`MIMOS-Tools-Ubuntu.zip`** | Run `./MIMOS/bin/MIMOS` |

Unzip the file and start the program. Java is included, and there is no installer.

- **Windows** may show a warning at the first start, because the program is not signed. Click **More info** and then **Run anyway**.
- **macOS** blocks programs that are not signed. Run `xattr -dr com.apple.quarantine MIMOS.app` once in a terminal before the first start.

---

## C++ Compiler

You need a compiler if a project contains C++ code. Java code works without one. `g++` is needed for simulation, and `clang++` is needed for symbolic execution.

### Windows

1. Install [MSYS2](https://www.msys2.org) and keep the default folder `C:\msys64`.
2. Run this command in the **UCRT64** terminal that opens at the end of the installation.

   ```
   pacman -S mingw-w64-ucrt-x86_64-gcc
   ```

3. Press the Windows key, type *environment variables*, and open **Edit environment variables for your account**. Select **Path**, click **Edit** and then **New**, and enter `C:\msys64\ucrt64\bin`.
4. Open a new Command Prompt and check the result with `g++ --version`.
5. Start MIMOS-Tools again.

For the symbolic execution of C++ code, also run `winget install LLVM.LLVM` and add `C:\Program Files\LLVM\bin` to **Path**. This compiler also needs the **Build Tools for Visual Studio** with the workload *Desktop development with C++*.

### macOS

```bash
xcode-select --install
```

### Ubuntu

```bash
sudo apt update
sudo apt install g++ clang
```

---

## Real-Time Kernel

You only need this to run generated code. To enable Real-time Ubuntu, run the following:

```bash
sudo add-apt-repository universe
sudo apt update
sudo apt install ubuntu-realtime
```

After installation, reboot the system for the RT kernel to take effect. After reboot, verify the RT kernel is active by running `uname -r`.

---

## Project Structure

All the projects used are in **`projects.zip`**. After unzipping, you will get a folder called **`projects`** containing the following sub-folders:

| Folder | Language | Content |
|---|---|---|
| `drone_design` | C++ | Altitude controller of a drone |
| `FlightControl` | Java | Flight controller of an aircraft |
| `Control_demo` | Java | Railway signaling controller |
| `Pacemaker` | Java | Pacemaker and heart |
| `Camera_pipeline` | C++ | Perception pipeline of a car |
| `Object-Detection` | C++ | Object detection with a neural network, needs Darknet |
| `variants` | | Other designs of these systems |

On macOS and Ubuntu, the path of a C++ project must not contain spaces.

To open a project, choose **File → Open**, navigate to the project directory, and double-click the **`project.ini`** file.

![file_select](https://github.com/user-attachments/assets/9bf6147b-cb41-4d7c-b2ef-aeccc07b00e9)

---

## Interface Overview

In the left panel of the main window, there are **three main tabs**:

- **Modelling Tab**
- **Task Tab**
- **Scheduler Tab**

*Double-click each tab to open it.*

![main](https://github.com/user-attachments/assets/349c24f5-2f33-436a-b181-54eaeba3b0de)

---

## Reproducing Figures

### Figure 4 (a) and (b) — *Simulation & Predicate Monitor* (Project: `drone_design`)

1. Open the project **`drone_design`**.
2. In the main modelling tab, click the **Simulate** button in the toolbar.
   - *A progress bar will appear in the bottom-right corner; when it disappears, the simulation is complete.*
3. To view simulation outputs, double-click the display node named **`Height`**.
   - *This will open the visualization window showing the waveforms.*
4. To view predicate monitor results, click the **Predicate Monitor** button in the main toolbar.
   - *The "Predicate Monitor" window will open and begin displaying the predicate evaluation timeline dynamically, showing the true/false status as it changes over time.*
   - *When the progress bar disappears, monitoring is complete.*

---

### Figure 4(d) — *Assertion and Abstraction* (Project: `drone_design`)

1. In the main modelling tab, click the **Assertion and Abstraction** button in the toolbar.
2. Set the parameters to **`40000`** and **`4`** respectively.
3. Click the **Start** button.

---

### *Symbolic Execution* (Project: `Control_demo`)

1. Click the **SE** button to open the **"Symbolic State Tree"** window.
2. Click **"Check All"** to get the symbolic execution result.

<img width="800" alt="symbolic_tree" src="https://github.com/user-attachments/assets/6901dc6b-d4f4-4922-86e9-3613a7daaa13" />

---

### *Object Detection* (Project: `Object-Detection`)

*Please use the **Interactive Simulation** button this time.*

> **Note:** This project runs on Ubuntu and requires **Darknet** to be built from source before running.

**Step 1 — Build Darknet from source**

Visit the official installation page: <https://pjreddie.com/darknet/install/>

Then build it from source by running:

```bash
git clone https://github.com/pjreddie/darknet.git
cd darknet
make
```

After a successful build, the darknet directory will contain the required files: the **`include/`** folder, **`libdarknet.a`**, and **`libdarknet.so`**.

**Step 2 — Set the Project Libraries path**

1. **Right-click** the project name in the main window and open **"Libraries Settings"**.
2. Set the **Path** to the **root of the compiled darknet directory** — i.e., the folder that directly contains **`include/`**, **`libdarknet.a`**, and **`libdarknet.so`**:

   ```
   /your/absolute/path/to/darknet
   ```

---

## Configuration for Object Detection

> **Important:** Before running the simulation for this project, you **must** update the hardcoded absolute paths in the C++ source code to match your local directory structure.

Inside the project's **`code`** folder, you will find three directories: **`imgs`**, **`object_detector`**, and **`res-imgs`**.

Locate the following two header files and update their path variables.

### 1. Update `Camera.h`

- Open **`Camera.h`** and locate the **`folderPath`** variable.
- Replace the string with the **absolute path** to the **`imgs`** folder on your local machine:

  ```cpp
  std::string folderPath = "/your/absolute/path/to/code/imgs";
  ```

### 2. Update `Roi_Network.h`

- Open **`Roi_Network.h`** and locate the following two variables:
  - **`outputFolderPath`** — Replace with the absolute path to the **`res-imgs`** folder.
  - **`cfgFilesPath`** — Replace with the absolute path to the **`object_detector`** folder.

  > ***Important:*** *You **MUST** leave the trailing slash (`/`) at the end of the `cfgFilesPath` string for the program to load the configuration files correctly.*

  ```cpp
  string cfgFilesPath = "/your/absolute/path/to/code/object_detector/";
  ```

---

For more detailed information, please refer to the **`Software_manual.pdf`**.
