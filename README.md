# Ting Ting Tale Talent Automation

Automated sanity testing for the **Ting Ting Tale** talent on Miko devices using the Miko3 Automation Framework.

## 1. Project Overview

This project contains an automated test flow designed to validate the major functionalities of the Ting Ting Tale talent.

The automation verifies talent launch, story playback, audio output, player controls, navigation, confirmation popups, and crash detection.

## 2. Test Coverage

The automation covers the following scenarios:

### 2.1 Talent Launch
- Navigate from the Root screen to the Apps screen.
- Open Search and search for Ting Ting Tale.
- Launch the talent.
- Verify that the stories home screen is displayed.

### 2.2 Story Playback and Controls
- Open a story.
- Validate story audio output.
- Verify pause and resume functionality.
- Verify next-page and previous-page navigation.

### 2.3 Leave Confirmation Popup
- Verify the leave confirmation popup.
- Select **No** and verify that the story continues.
- Select **Yes** and verify navigation back to the stories home screen.

### 2.4 Story End Screen
- Navigate through story pages until the End screen appears.
- Verify the **Next**, **Repeat**, and **Home** buttons.

### 2.5 Exit Navigation
- Verify the exit confirmation popup.
- Test both **No** and **Yes** actions.
- Verify navigation back to the Root screen.

### 2.6 Crash Verification
- Verify that no application crash is detected during the completed test flow.

## 3. Repository Structure

```text
Ting_Ting_Tale_Talent_Automation/
│
├── ting_ting_tale_flow.py
└── README.md
```

## 4. Framework Dependency

This automation is built on the existing **Miko3 Automation Framework**.

It depends on the following framework modules:

- `framework.base.base_talent`
- `tests.sanity.Third_party_talents.audio_validation`

**Important:** This repository contains the Ting Ting Tale automation test module, not the complete Miko3 Automation Framework. The framework must be available separately to execute the test.

Framework repository:

https://github.com/kotharimanthan27/Miko3AutomationCode

## 5. Prerequisites

Before executing the automation, ensure the following are available:

- Python 3.8 or later, subject to framework compatibility.
- Miko3 Automation Framework.
- Android Debug Bridge (ADB).
- A connected and accessible Miko device.
- Required Python dependencies installed from the framework's `requirements.txt`.
- Framework configuration file available at `config/config.yaml`.

## 6. Configuration

The automation reads its configuration from the framework's `config/config.yaml` file.

Add the following configuration under the existing `talents` section:

```yaml
talents:
  ting_ting_tale:
    display_name: "Ting Ting Tale"
    package: "com.miko.storytime"
    activity: ".main_story.view.GameActivity"
```

The test also supports additional configuration sections:

| Configuration | Description |
|---|---|
| `coordinates` | Screen interaction coordinates |
| `timings` | Wait durations and verification timeouts |
| `test_options` | Playback duration, story selection, and swipe behavior |
| `stories` | Story names and their card coordinates |
| `search_config` | Talent search settings |

Configuration values can override the default values defined in `ting_ting_tale_flow.py`.

### Important: Coordinate Calibration

Some default coordinates in the Python file are marked `TODO` and are placeholders.

Before executing the automation:

1. Connect the target Miko device.
2. Enable Pointer Location in Developer Options.
3. Capture the actual screen coordinates.
4. Update the placeholder coordinates in the Python file or framework configuration.
5. Verify the coordinates on the target device.

Incorrect coordinates may cause automation failures.

## 7. Execution

The test provides a standalone entry point through the Miko3 framework:

```python
if __name__ == "__main__":
    TingTingTaleFlowTest.run_standalone()
```

To execute the test:

1. Make sure the Miko3 framework is available locally.
2. Activate the framework's Python virtual environment.
3. Install the required dependencies.
4. Configure `config/config.yaml`.
5. Connect the Miko device and verify ADB connectivity.
6. Execute the test from the framework environment.

The framework's standalone runner handles:

- Loading the framework configuration.
- Initializing the ADB connection.
- Creating the test instance.
- Executing the automation flow.
- Generating the HTML execution report.

**Note:** The framework must be available at the expected relative location or its root must be added to Python's module search path.

## 8. Execution Reports

Execution artifacts are generated under the framework's configured reporting output directory.

Typical artifacts include:

- HTML execution report.
- Execution logs.
- Screenshots.
- Additional test evidence.

Each execution uses a timestamped output folder.

## 9. Important Notes

- Ensure the Miko device is connected and accessible through ADB.
- Verify all placeholder coordinates before testing.
- Confirm the talent package and activity names against the target build.
- Story selection can be randomized or controlled through configuration.
- Execution requires the Miko3 Automation Framework and its supporting modules.

## 10. Author

**Automation:** Ting Ting Tale Talent Sanity Automation  
**Framework:** Miko3 Automation Framework
