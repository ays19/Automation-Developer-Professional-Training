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
    └── State Machines/
        ├── Main.xaml
        └── project.json
```

## Projects Overview

| Project | Folder | Framework / Language | Dependencies | Summary |
| :--- | :--- | :--- | :--- | :--- |
| **AirConditioning_Representation_Windows** | `Process/Air Conditioning Representation` | Windows / Visual Basic | `UiPath.System.Activities` `22.10.4` | Interactive AC state machine simulation |
| **AutomatedPayment_Windows** | `Process/State Machines` | Windows / Visual Basic | `UiPath.System.Activities` `22.10.4` | Interactive payment & balance state machine |

### 1. Air Conditioning Representation (`Process/Air Conditioning Representation`)
- **Workflow (`Main.xaml`):** Implements a UiPath `StateMachine` simulating an air conditioner starting at `23°C` in `Idle State`.
- **Behavior:**
  - Prompts the user via `InputDialog` to enter a desired temperature or choose `Turn OFF`.
  - Validates numeric input and clamps the target temperature to the `15°C–30°C` operating range.
  - Transitions to `Heat State` when `Desired > Current`, `Cold State` when `Desired < Current`, logs `"No change needed."` and returns to `Idle State` when equal, or exits to `Turning OFF` on `Turn OFF` / non-numeric input.

### 2. Automated Payment (`Process/State Machines`)
- **Workflow (`Main.xaml`):** Implements a UiPath `StateMachine` (`AutomatedPayment_Windows`) simulating account balance and payment processing.
- **Behavior:**
  - `Get Initial Balance`: Prompts for the starting balance via `InputDialog` and validates numeric input.
  - `Get Payment value`: Prompts for a payment amount and validates numeric input.
  - `Make Payment` / `Deny Payment`: Deducts the payment when `CurrentBalance >= PaymentValue`, or displays an insufficient-funds message when `CurrentBalance < PaymentValue`, prompting the user (`Yes`/`No`) to continue or exit.
  - `Final State`: Displays `"Process finished."` on invalid input or when the user chooses `No`.

## Getting Started

1. **Prerequisites:** Install [UiPath Studio](https://www.uipath.com/) on Windows.
2. **Clone the repository:**
   ```bash
   git clone https://github.com/ays19/Automation-Developer-Professional-Training.git
   ```
3. **Open a project:** Launch UiPath Studio and open the `project.json` file inside the desired folder under `Process/`.
4. **Restore & run:** Allow UiPath Studio to restore the NuGet activity packages automatically, then run `Main.xaml` from Studio.
