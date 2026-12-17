
# Ting Ting Tale Talent Automation

Automated sanity testing for the **Ting Ting Tale** talent on Miko devices using the Miko3 Automation Framework.

## Project Overview

This project contains an automated test flow designed to validate the major functionalities of Ting Ting Tale, including story playback, audio validation, player controls, navigation, exit popups, and crash verification.

## Test Coverage

The automation covers the following scenarios:

1. **Talent Launch**
   - Navigate from the Root screen to Apps.
   - Search for Ting Ting Tale.
   - Launch the talent and verify the stories home screen.

2. **Story Playback and Controls**
   - Open a story.
   - Validate story audio.
   - Verify pause and resume functionality.
   - Verify next-page and previous-page navigation.

3. **Leave Confirmation Popup**
   - Verify the leave confirmation popup.
   - Select No and verify that the story continues.
   - Select Yes and verify navigation back to the stories screen.

4. **Story End Screen**
   - Navigate through story pages until the End screen appears.
   - Verify Next, Repeat, and Home buttons.

5. **Exit Navigation**
   - Verify the exit confirmation popup.
   - Test No and Yes actions.
   - Navigate back to the Root screen.

6. **Crash Verification**
   - Verify that no crash was detected during the completed test flow.

## Repository Structure

```text
Ting_Ting_Tale_Talent_Automation/
│
├── ting_ting_tale_flow.py
└── README.md
```

## Framework Dependency

This test is built on the existing **Miko3 Automation Framework**.

It depends on framework modules including:

- `framework.base.base_talent`
- `tests.sanity.Third_party_talents.audio_validation`

The test file is not a fully independent automation framework. The Miko3 framework repository must be available for execution.

## Prerequisites

- Python 3.8 or later, subject to the framework's supported environment.
- Miko3 Automation Framework.
- Android Debug Bridge (ADB).
- A connected and accessible Miko device.
- Required Python packages installed from the framework's dependency file.
- Framework configuration file at `config/config.yaml`.

## Configuration

The test reads its settings from:

```yaml
talents:
  ting_ting_tale:
    display_name: "Ting Ting Tale"
    package: "com.miko.storytime"
    activity: ".main_story.view.GameActivity"
```

Additional configurable sections include:

- `coordinates` — screen interaction coordinates.
- `timings` — waits and verification durations.
- `test_options` — playback duration, story selection, swipe behavior, and other test options.
- `stories` — story names and their card coordinates.
- `search_config` — talent search text.

The test provides default values in `ting_ting_tale_flow.py`. Configuration values can override these defaults.

**Important:** Some default coordinates are marked `TODO` and are placeholders. Capture and validate the actual coordinates on the target device before executing the test.

## Execution

The test provides a standalone entry point through the framework:

```python
if __name__ == "__main__":
    TingTingTaleFlowTest.run_standalone()
```

The framework's standalone runner:

1. Loads `config/config.yaml`.
2. Initializes the ADB connection.
3. Creates the test instance.
4. Executes the test.
5. Generates an HTML execution report.

Run the test from the Miko3 framework environment, with the required configuration and dependencies available.

## Execution Reports

Execution artifacts are generated under the configured reporting output directory.

Typical artifacts include:

- HTML execution report.
- Execution logs.
- Screenshots.
- Additional test evidence.

Each execution uses a timestamped folder.

## Notes

- Ensure the Miko device is connected and accessible through ADB.
- Verify all placeholder coordinates before testing.
- Confirm the talent package and activity names against the target build.
- Story selection can be randomized or controlled through configuration.
- The test depends on the Miko3 framework and its supporting modules.
