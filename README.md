# MIMOS-Tools

---

## Prerequisites

Before you begin, ensure your system meets the following requirements:

- **Operating System:** Ubuntu
- **Dependencies:** A GCC toolchain with C++ support (`g++`) must be pre-installed.

> *Tip: You can install this on Ubuntu by running `sudo apt install build-essential`*

---

## Download Instructions

The software tools and project files are hosted on the **GitHub Releases page**. To download them:

1. On the main page of this repository, look at the right sidebar and click on **Releases**.
2. Find the latest release (**Tools_and_Projects**) and expand the **Assets** section at the bottom.
3. Download the following two `.zip` files to your local machine:
   - **`MIMOS-Tools-Ubuntu.zip`**
   - **`projects.zip`**

---

## Running the Software

1. Extract the downloaded **`MIMOS-Tools-Ubuntu.zip`** file.
2. Open your terminal and navigate to the **`bin/`** directory inside the extracted folder.
3. Run the executable file: `./mimos-desktop`

---

## Project Structure

All the projects used are in **`projects.zip`**. After unzipping, you will get a folder called **`projects`** containing the following sub-folders:

| Folder | Used In |
|---|---|
| `drone_design` | Section 4 — *Key Features of MIMOS-Tools* |
| `FlightControl` | Section 5.1 |
| `Control_demo` | Section 5.2 |
| `object-Detection` | Section 5.3 |

To open a project, choose **File → Open Project**, navigate to the project directory, and double-click the **`project.ini`** file.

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

### Figure 4 — *Simulation & Predicate Monitor* (Project: `drone_design`)

1. Open the project **`drone_design`**.
2. In the main modelling tab, click the **Simulate** button in the toolbar.
   - *A progress bar will appear in the bottom-right corner; when it disappears, the simulation is complete.*
3. To view simulation outputs, double-click the display node named **`height`**.
   - *This will open the visualization window showing the waveforms.*
4. To view predicate monitor results, click the **Predicate Monitor** button in the main toolbar.
   - *The "Predicate Monitor" window will open and begin displaying the predicate evaluation timeline dynamically, showing the true/false status as it changes over time.*
   - *When the progress bar disappears, monitoring is complete.*

---

### Figure 6 — *Assertion and Abstraction* (Project: `drone_design`)

1. In the main modelling tab, click the **Assertion and Abstraction** button in the toolbar.
2. Set the parameters to **`40000`** and **`4`** respectively.
3. Click the **Start** button.

---

### Figure 7 — *Scheduler / Gantt Chart* (Project: `drone_design`)

1. In the project tree on the left, double-click **Scheduler** to open the scheduler configuration tab.
2. Under **Platform** settings, configure **4 cores**.
3. Select the **Global RM** scheduling policy.
4. Choose **Simulation** mode for the analysis and run the simulation.
   - *A Gantt chart will be displayed.*

---

### Figure 9 — *FlightControl Simulation* (Project: `FlightControl`)

- **Figures (b), (c), (d):** Run the simulation and double-click the display windows named **`h`**, **`vz`**, and **`va`** respectively.
- **Figure (e):** Click the **E2E** button on the toolbar and select the **source and sink node pair**.

---

### Section 5.2 — *Symbolic Execution* (Project: `Control_demo`)

1. Click the **SE** button to open the **"Symbolic State Tree"** window.
2. Click **"Check All"** to get the symbolic execution result.

<img width="3332" height="1756" alt="symbolic_tree" src="https://github.com/user-attachments/assets/6901dc6b-d4f4-4922-86e9-3613a7daaa13" />

---

### Section 5.3 — *Object Detection* (Project: `object-Detection`)

*Please use the **Interactive Simulation** button this time.*

> **Note:** This project requires **Darknet** to be built from source before running.

**Step 1 — Build Darknet from source**

Visit the official installation page: https://pjreddie.com/darknet/install/

Then build it from source by running:

```bash
git clone https://github.com/pjreddie/darknet.git
cd darknet
make
```

After a successful build, the darknet directory will contain the required files: the **`include/`** folder, **`libdarknet.a`**, and **`libdarknet.so`**.

**Step 2 — Set the Project Libraries path**

1. **Right-click** the project name in the main window and open **"Project Libraries"**.
2. Set the **Path** to the **root of the compiled darknet directory** — i.e., the folder that directly contains **`include/`**, **`libdarknet.a`**, and **`libdarknet.so`**.

```
/your/absolute/path/to/darknet
```

---

## Configuration for Object Detection

> **Important:** Before running the simulation for this project, you **must** update the hardcoded absolute paths in the C++ source code to match your local directory structure.

Inside the project's **`code`** folder, you will find three directories: **`imgs`**, **`object_detector`**, and **`res-imgs`**.

Locate the following two header files and update their path variables:

---

### **1. Update `Camera.h`**

- Open **`Camera.h`** and locate the **`folderPath`** variable.
- Replace the string with the **absolute path** to the **`imgs`** folder on your local machine.

```cpp
std::string folderPath = "/your/absolute/path/to/code/imgs";
```

---

### **2. Update `Roi_Network.h`**

- Open **`Roi_Network.h`** and locate the following two variables:
  - **`outputFolderPath`** — Replace with the absolute path to the **`res-imgs`** folder.
  - **`cfgFilesPath`** — Replace with the absolute path to the **`object_detector`** folder.

> ***Important:*** *You **MUST** leave the trailing slash (`/`) at the end of the `cfgFilesPath` string for the program to load the configuration files correctly.*

```cpp
string cfgFilesPath = "/your/absolute/path/to/code/object_detector/";
```

---

---

For more detailed information, please refer to the **`Software_manual.pdf`**.
