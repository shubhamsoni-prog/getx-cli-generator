# 🚀 GetX Module CLI Generator

This repository provides two simple command-line scripts (`.sh` and `.dart`) to automate the creation of new feature modules and routing in a Flutter project structured using the **GetX Modular Pattern** (View, Controller, Binding).

It is specifically tailored to the project structure:
- **Modules:** `lib/app/modules/<feature_name>/`
- **Routes:** `lib/app/routes/app_routes.dart` and `lib/app/routes/app_pages.dart`

## ⚙️ How It Works

1.  **`getx_cli.sh` (Bash):** Creates the required folders (`bindings`, `controllers`, `views`) and boilerplate Dart files, enforcing `snake_case` for files and `UpperCamelCase` for classes.
2.  **`route_injector.dart` (Dart):** Safely reads and updates `app_routes.dart` (adds the route constant) and `app_pages.dart` (adds imports and the GetPage block).

## 🛠️ Setup and Usage

Follow these steps to quickly generate a new page, complete with routes:

### Step 1: Clone the Scripts

Copy both `getx_cli.sh` and `route_injector.dart` into the **root directory** of your Flutter project.

### Step 2: Grant Execution Permission

Make the Bash script executable once:

```bash
chmod +x getx_cli.sh