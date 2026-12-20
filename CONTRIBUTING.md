# C++ Style & Naming Guide
The following is a reference for our basic coding practices 
---

## 1. Naming Conventions

| Element | Convention | Example |
| :--- | :--- | :--- |
| **Classes & Structs** | `PascalCase` | `IntakeSubsystem`, `SwerveModule` |
| **Functions & Methods** | `camelCase` (verb + noun) | `calculateOutput()`, `setTargetAngle()` |
| **Local Variables** | `camelCase` (descriptive nouns) | `motorSpeed`, `currentAngle` |
| **Member Variables** | `m_` + `camelCase` | `m_leftMotor`, `m_targetRPM` |
| **Constants** | `k` + `PascalCase` | `kWheelRadiusMeters`, `kMaxSpeed` |
| **Booleans** | `is`, `has`, `can`, or `should` | `isAligned`, `hasGamePiece()` |
| **Files** | `PascalCase` (matching class) | `IntakeSubsystem.h`, `IntakeSubsystem.cpp` |

---

## 2. General Codebase Rules

### File Headers & Organization
* **Logical File Names:** File names must clearly reflect their purpose and match the primary class defined inside them (`ShooterSubsystem.h` / `ShooterSubsystem.cpp`).
* **Header Comment Block:** Every `.h` and `.cpp` file must start with a brief comment block containing the **Original Author**, **Date Created**, and a **Short Description** of what the file does:
  ```cpp
  /**
   * Author: John D. Rockefeller
   * Created: 2026-10-15
   * Description: Controls the intake rollers and deployment pivot.
   * Last Updated: 2026-10-16
   * By Who: Henry Flagler
   */
  ```

### Functions & Methods (Use Action Verbs)
Functions *do* things, so they should start with a strong verb. Variables *are* things, so they should be nouns.
* **Good:** `resetEncoder()`, `updateOdometry()`, `getFilteredValue()`
* **Avoid:** `encoder()`, `odometry()`, `value()` *(these look like variables)*

### Booleans (Ask a Question)
Name boolean variables and functions so they read naturally inside an `if` statement using prefixes like `is`, `has`, `can`, or `should`.
* **Good:** `bool isAtTarget`, `bool hasGamePiece()`, `bool canShoot`
* **Avoid:** `bool target`, `bool status`, `bool flag`

### Always Append Units to Physical Quantities
When working with hardware, physics, or timers, include the unit at the end of the variable or constant name. This prevents unit-mismatch bugs (such as passing degrees into a function expecting radians).
* **Good:** `timeoutMs`, `distanceMeters`, `angleRadians`, `wheelDiameterInches`
* **Avoid:** `timeout`, `distance`, `angle`

### No Single-Letter Variables
Use descriptive names everywhere so anyone reading your code understands what a variable holds without guessing. **Only two exceptions apply:**
1. **Standard loop counters:** `i`, `j`, `k`
2. **Explicit Cartesian coordinates:** `x`, `y`, `z`
