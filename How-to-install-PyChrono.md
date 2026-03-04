# 🚀 PyChrono Installation Guide

This guide walks you through the installation of [PyChrono](https://projectchrono.org/) for use in this project.

---

## 🐍 1. Install Anaconda or Miniconda

Follow the official [Miniconda installation guide](https://www.anaconda.com/docs/getting-started/miniconda/install#macos-linux-installation) for your platform (Windows, macOS, or Linux).

---

## ⚙️ 2. Automated Setup

### ✅ Windows Users

1. Download the file `install/install_pychrono_windows.txt`.
2. Rename it to `install/install_pychrono_windows.bat`.
3. Open **Command Prompt** and run:

   ```bash
   install_pychrono_windows.bat
   ```

4. ➡️ [Skip to Step 5: Copy the Demos and Test the Installation](#-step-5-copy-the-demos-and-test-the-installation)

---

### ✅ Linux Users

1. Download the file `install/install_pychrono_linux.sh`.
2. Open a terminal and make the script executable:

   ```bash
   chmod +x install_pychrono_linux.sh
   ```

3. Run the script:

   ```bash
   ./install_pychrono_linux.sh
   ```

4. ➡️ [Skip to Step 6: Run the Code](#-step-6-run-the-code)

---

### ✅ MacOS Users

1. Download the file `install/install_pychrono_macos.sh`.
2. Open a terminal and make the script executable:

   ```bash
   chmod +x install_pychrono_macos.sh
   ```

3. Run the script:

   ```bash
   ./install_pychrono_macos.sh
   ```

4. Initialize Conda for zsh shell
   ```bash
   /opt/miniconda3/bin/conda init zsh
   ```

5. Restart the shell
   ```bash
   exec zsh
   ```

6. Activate the PyChrono Conda environment
   ```bash
   conda activate chrono
   ```

7. Set the PYTHONPATH environment variable
   ``` bash
   export PYTHONPATH=$(conda info --base)/envs/chrono/share/chrono/python
   ```

8. ➡️ [Skip to Step 6: Run the Code](#-step-6-run-the-code)

> [!NOTE]  
> Steps 4-7 need to be run every time you want to use pychrono.

---

## 🛠 3. Manual Setup Procedure (All Platforms)

### 🔧 Step 1: Add the `conda-forge` channel

Open a terminal (Windows users: use PowerShell or Anaconda Prompt):

```bash
conda config --add channels http://conda.anaconda.org/conda-forge
```

---

### 🔧 Step 2: Create a new Conda environment

```bash
conda create -n chrono python=3.12
```

Activate the environment:

```bash
conda activate chrono
```

To deactivate:

```bash
conda deactivate
```

**Stay in the environment** during the following steps.

---

### 🔧 Step 3: Install PyChrono dependencies

```bash
conda install -c conda-forge numpy=2.3.5
conda install -c conda-forge matplotlib
conda install -c conda-forge irrlicht=1.8.5
conda install -c conda-forge pytz
conda install -c conda-forge scipy
conda install -c conda-force pyyaml
pip install ruamel.yaml deap pymoo
```

---

### 🔧 Step 4: Download and install PyChrono package

Visit the [package repo](https://anaconda.org/projectchrono/pychrono/files?page=3) and download the correct version for your platform:

- **macOS**: `osx-arm64/pychrono-9.0.1-py312h70deae4_6418.conda`
- **Windows**: `win-64/pychrono-9.0.1-py312h84d2775_6211.conda`
- **Linux**: `linux-64/pychrono-9.0.1-py312hf1de3a3_6463.conda`

After downloading, open a terminal, change to the directory where the file was saved (for example, ~/Downloads), and install it (Linux example shown):

```bash
cd ~/Downloads
conda install pychrono-9.0.1-py312hf1de3a3_6463.conda
```

> [!NOTE]
> **macOS users**: You may also need to set the `PYTHONPATH`:

```bash
export PYTHONPATH=$HOME/miniconda3/envs/chrono/share/chrono/python
```

---

### 📁 Step 5: Copy the Demos and Test the Installation

1. Navigate to the folder where you want to save the demo files:

   ```bash
   mkdir ~/pychrono_demos
   cd ~/pychrono_demos
   ```

2. Copy the demo files:

   ```bash
   cp -r $PYTHONPATH/pychrono/demos/* .
   ```

3. Run a demo to verify the installation:

   ```bash
   cd mbs
   python demo_MBS_revolute.py
   ```

---

### 🚦 Step 6: Run the Code

1. Clone the repository:

   ```bash
   git clone https://github.com/andrealaffly/UAV_Sim_PyChrono.git
   cd UAV_Sim_PyChrono
   ```

2. Run the simulation:

   ```bash
   python main.py
   ```

---