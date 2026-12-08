# Automation Developer Professional Training

UiPath Studio training processes and workflow exercises built during the Automation Developer Professional Training program.

## Repository Structure

```text
.
├── .gitignore
├── README.md
└── Process/
    ├── Air Conditioning Representation/
    │   ├── Main.xaml
    │   └── project.json
    └── state machine/
        ├── entry-points.json
        ├── Main.xaml
        ├── project.json
        ├── project.uiproj
        ├── state machine.xaml
        ├── .project/
        ├── .settings/
        └── .tmh/
```

## Projects Overview

| Project | Folder | Framework / Language | Dependencies | Summary |
| :--- | :--- | :--- | :--- | :--- |
| **AirConditioning_Representation_Windows** | `Process/Air Conditioning Representation` | Windows / Visual Basic | `UiPath.System.Activities` `22.10.4` | Interactive AC state machine simulation |
| **state machine** | `Process/state machine` | Windows / Visual Basic | `UiPath.System.Activities` `26.4.1-preview` | State machine practice process scaffold |

### 1. Air Conditioning Representation (`Process/Air Conditioning Representation`)
- **Workflow (`Main.xaml`):** Implements a UiPath `StateMachine` simulating an air conditioner starting at `23°C` in `Idle State`.
- **Behavior:**
  - Prompts the user via `InputDialog` to enter a desired temperature or choose `Turn OFF`.
  - Validates numeric input and clamps the target temperature to the `15°C–30°C` operating range.
  - Transitions to `Heat State` when `Desired > Current`, `Cold State` when `Desired < Current`, logs `"No change needed."` and returns to `Idle State` when equal, or exits to `Turning OFF` on `Turn OFF` / non-numeric input.

### 2. State Machine Practice (`Process/state machine`)
- **Workflow (`Main.xaml`, `state machine.xaml`):** UiPath Studio 26.x process scaffold (`project.uiproj`, `entry-points.json`, and project settings) with an in-progress `Flowchart` containing a `StateMachine` initialized at the `Get Initial Balance` state.

## Getting Started

1. **Prerequisites:** Install [UiPath Studio](https://www.uipath.com/) on Windows.
2. **Clone the repository:**
   ```bash
   git clone https://github.com/ays19/Automation-Developer-Professional-Training.git
   ```
3. **Open a project:** Launch UiPath Studio and open the `project.json` (or `project.uiproj`) file inside the desired folder under `Process/`.
4. **Restore & run:** Allow UiPath Studio to restore the NuGet activity packages automatically, then run `Main.xaml` (or `state machine.xaml`) from Studio.
