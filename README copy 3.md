# Waffle Environment: DronesMeBoy 🚁🌍

Welcome to the **Waffle Environment (DronesMeBoy)** repository! This project is a highly sophisticated end-to-end framework built in **Unreal Engine 5.7**. It bridges the gap between high-fidelity vehicle/drone simulation using **AirSim** and real-world 3D geospatial environment integration using **Cesium for Unreal**. 

Whether you are performing autonomous drone testing, mapping geospatial assets, or building a smart-city simulator, this project provides a solid, pre-configured foundation.

---

## 🌟 Key Features

*   **Real-World Geospatial Mapping:** Seamlessly streams 3D map tiles, terrain, and satellite imagery globally via **Cesium for Unreal**.
*   **High-Fidelity Drone/Vehicle Simulation:** Fully integrated **AirSim** plugin for realistic physics, environmental interactions, sensory perception (Lidar, RGB cameras, depth cameras), and autonomous system testing.
*   **Pre-Configured Map:** Includes the `wafflesim1.umap` map environment ready for spatial simulation and testing.
*   **C++ & Blueprint Ready:** A hybrid framework utilizing Unreal Engine C++ architecture with Blueprints for quick iteration and system scaling.
*   **Python/C++ API Support:** Exposes AirSim environments to external Python scripts for deep learning, computer vision, and reinforcement learning training.

---

## 🛠️ Technology Stack

*   **Game Engine:** Unreal Engine 5.7
*   **Languages:** C++, Python (for AirSim External Scripts), Blueprint Visual Scripting
*   **Core Plugins:**
    *   [Microsoft AirSim](https://microsoft.github.io/AirSim/)
    *   [Cesium for Unreal](https://cesium.com/platform/cesium-for-unreal/)
*   **Build Tools:** Visual Studio 2022, MSBuild, UnrealBuildTool

---

## 📁 Repository Structure / Project Architecture

An extensive breakdown of the workspace to help you navigate:

```text
dronesmeboy/
│
├── Binaries/                  # Compiled C++ executables and dynamically linked libraries (.dlls) for the Editor.
├── Config/                    # Core Unreal Engine configuration files (Inputs, Engine settings, Game rules).
├── Content/                   # Static meshes, blueprints, textures, and maps.
│   ├── wafflesim1.umap        # The primary simulation map.
│   └── CesiumSettings/        # Settings and Ion server configurations for Cesium.
├── DerivedDataCache/          # Auto-generated cache representing processed assets (DDC). Speeds up load times.
├── Intermediate/              # Temporary files generated during engine builds (e.g., Object files, cached PIP installs).
├── Plugins/                   # Third-party extensions integrated into the environment.
│   ├── AirSim/                # Provides drone/vehicle physics, sensors, and remote API access.
│   └── CesiumForUnreal/       # Streams 3D tilespaces and high-resolution global topographical data.
├── Saved/                     # Autosaves, logs, crash reports, and local configuration files.
├── Source/                    # Customized C++ source code for the project.
│   ├── dronesmeboy/           # Core Project C++ Module (dronesmeboy.Build.cs, etc.)
│   ├── dronesmeboy.Target.cs  # Build targets for standard gameplay.
│   └── dronesmeboyEditor.Target.cs # Build targets for Unreal Editor functionality.
└── dronesmeboy.uproject       # The master configuration file that binds the Unreal Engine project together.
```

---

## 💻 Prerequisites

Before pulling the repository, ensure your development machine has the following tools installed:

1.  **Unreal Engine 5.7**: Installed via the Epic Games Launcher or built from source.
2.  **Visual Studio 2022**: Make sure to include the **Game development with C++** workload.
3.  **Python 3.8+** (Optional but recommended): For running AirSim interaction scripts and autonomous algorithms.
4.  **Cesium Ion Account** (Optional but recommended): To stream premium real-world 3D environments.

---

## 🚀 Installation & Setup

1.  **Open the Workspace:**
    Navigate to your local repository directory: `d:\Waffleenvironment\dronesmeboy`.

2.  **Generate Visual Studio Project Files:**
    Right-click on `dronesmeboy.uproject` and select **Generate Visual Studio project files**. This will rebuild the `.sln` (Solution) file based on the `Source/` and `Plugins/` directories.

3.  **Compile the Project:**
    Open `dronesmeboy.sln` in Visual Studio 2022. Ensure your build configuration is set to **Development Editor** and **Win64**. Press `F5` or select **Build > Build Solution**.

4.  **Open Unreal Engine Editor:**
    Once compiled successfully, double-click `dronesmeboy.uproject` to open the game in Unreal Engine 5.7.

---

## 🎮 Usage and Running the Simulation

1.  In the Unreal Engine Editor, navigate to the Content Browser.
2.  Open `Content/wafflesim1.umap`.
3.  Hit the **Play** button in the editor.
4.  If AirSim is active, you will be prompted with the AirSim vehicle choice (Multirotor/Car).
5.  *(Optional)* Run your external Python scripts to connect to AirSim via port `41451` and control the drones programmatically.

---

## 🧩 Plugins Deep-Dive

### 🚁 AirSim
AirSim is configured to run automatically on Play. It provides endpoints for programmatic control of vehicles.
*   **Sensors included:** Cameras (Depth, Segmentation, FPV), Lidar, IMU, GPS.
*   **Configuration:** The AirSim settings file is typically located at `~/Documents/AirSim/settings.json`. You can modify this file to change weather, time of day, hardware-in-the-loop (HITL) simulation, and vehicle types.

### 🌍 Cesium for Unreal
Cesium bridges the Unreal system with real-world map metrics.
*   To enable massive city-scans or topographical maps, log in to **Cesium Ion** from within the Unreal Editor's Cesium panel.
*   Drop a `Cesium3DTileset` actor into the `wafflesim1.umap` scene to stream real-world locations. AirSim drones will treat these 3D constructs as solid physics objects, allowing you to fly over actual cities, scanning complex terrain.

---

## ⚙️ Development & Modding

**Modifying the Drone Framework:**
To write custom C++ logic (e.g., custom sensor payloads, custom flight dynamics), add your objects to the `Source/dronesmeboy/` directory.

```cpp
// dronesmeboy.Build.cs dependencies:
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "EnhancedInput" });
```

---

## 🛑 Troubleshooting

*   **Failed to compile `AirSim` or `CesiumForUnreal`?**
    Delete the `Binaries` and `Intermediate` folders, then right-click the `.uproject` and select "Generate Visual Studio project files". Build again in Visual Studio.
*   **AirSim won't connect to external Python scripts?**
    Ensure your firewall isn't blocking TCP port `41451`.
*   **Map loads with grey grids instead of terrain?**
    Ensure you are connected to the internet, as Cesium streams map tiles dynamically. Check your Cesium API token in the settings.

---

## 🤝 Contributing

1.  Fork the repository.
2.  Create your feature branch (`git checkout -b feature/NewDroneFeature`).
3.  Commit your changes (`git commit -m 'Added specific Lidar model'`).
4.  Push to the branch (`git push origin feature/NewDroneFeature`).
5.  Open a Pull Request.

---

## 📜 License

This project incorporates the [AirSim](https://github.com/microsoft/AirSim) and [Cesium](https://github.com/CesiumGS/cesium-unreal) plugins. Please refer to `Plugins/CesiumForUnreal/LICENSE` and equivalent AirSim repositories for specific third-party licensing. Code specific to `dronesmeboy` is provided "as is" without liability.
