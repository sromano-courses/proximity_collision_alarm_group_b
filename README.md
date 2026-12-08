# ProximityCollisionAlarm

*ProximityCollisionAlarm* is a proximity warning system built on a Raspberry Pi that measures the distance to an approaching obstacle, activates an audible collision alarm when the obstacle gets too close, and lets an operator silence the alarm via a pushbutton.

## System Components

| Component | Role in the System |
| :--- | :--- |
| **Ultrasonic distance sensor** | Measures the distance to an approaching obstacle |
| **Active buzzer module** | Raises an audible collision alarm when the obstacle is too close |
| **Pushbutton** | Allows the operator to silence the audible alarm |

## Instructions for You

You are asked to implement the *ProximityCollisionAlarm* system and its `main.py` execution loop so that it runs correctly on the Raspberry Pi (and with `mock/GPIO.py` when running on your PC).

### Rules for Everyone

- You **CAN** collaborate with the members of your assigned team, but you **CANNOT** interact with other teams.
- You **MUST** use **only** the `RPi.GPIO` library (and the provided `mock/GPIO.py` when running on your PC) to interact with all sensors and actuators. External sensor or actuator wrapper libraries are **NOT** allowed.
- You **CAN** use **Microsoft 365 Copilot** (<https://m365.cloud.microsoft/login>, log in with your UNISA account) as your **ONLY** Large Language Model (LLM), and a web browser using **exclusively DuckDuckGo** (<https://duckduckgo.com>) with **all AI features disabled** as your **ONLY** search engine.
- You **CANNOT** use any other AI tools, chatbots, LLMs, or other search engines (e.g., Google, Bing).
- You **CANNOT** change the signatures of the provided methods, move the provided methods to other classes, or change the names of the provided classes.
- The *ProximityCollisionAlarm* requirements are divided into **5 FUNCTIONAL BLOCKS**, which serve as a to-do list. Address them **one at a time, following the order in which they are provided.**
- Each time you complete a **Functional Block**, **COMMIT** your changes.
- Whenever a Functional Block requires you to handle an error situation, raise a `ProximityCollisionAlarmError` exception. Do **NOT** add error checks that are not required.

## Project Structure

```
proximity_collision_alarm/
├── mock/
│   ├── __init__.py                       # Marks mock as a Python package
│   └── GPIO.py                           # Mock of the RPi.GPIO library (for PC development)
├── proximity_collision_alarm_error.py    # ProximityCollisionAlarmError exception
├── proximity_collision_alarm.py          # ProximityCollisionAlarm class (to be implemented)
├── main.py                               # Live execution loop on Raspberry Pi (to be implemented)
└── README.md
```

## Functional Blocks

### Functional Block #1 – Measure Obstacle Distance

**Signature:** `ProximityCollisionAlarm.get_distance(self) -> float`

**What to implement:**

- Measure the distance (in centimeters) to the nearest obstacle using the ultrasonic distance sensor.
- Return the measured distance as a `float` rounded to `2` decimal places.
- The valid measurement range is `[2.0, 400.0]` cm (inclusive).
- If the measurement times out or the computed distance is outside `[2.0, 400.0]` cm, raise a `ProximityCollisionAlarmError`.

> **Reminder:** Once you complete Functional Block #1, **COMMIT** your changes before moving on to Functional Block #2.

---

### Functional Block #2 – Control the Alarm Buzzer

**Signature:** `ProximityCollisionAlarm.set_buzzer(self, state: bool) -> None`

**Parameters:**

- `state (bool)`: `True` to turn the alarm buzzer ON, `False` to turn it OFF.

**What to implement:**

- Validate that `state` is a boolean (`isinstance(state, bool)`). If not, raise a `ProximityCollisionAlarmError`.
- Turn the active buzzer ON (`True`) or OFF (`False`) and update `self.alarm_on = state`.

> **Reminder:** Once you complete Functional Block #2, **COMMIT** your changes before moving on to Functional Block #3.

---

### Functional Block #3 – Automatically Update the Collision Alarm

**Signature:** `ProximityCollisionAlarm.update_alarm(self) -> None`

**What to implement:**

- Retrieve the obstacle distance by calling `self.get_distance()`.
- If `self.get_distance()` raises a `ProximityCollisionAlarmError`, do **NOT** catch it: let it propagate to the caller, leaving the buzzer and `self.alarm_on` unchanged.
- If `distance < 20.0` cm, turn the alarm buzzer **ON** by calling `self.set_buzzer(True)`.
- Otherwise (`distance >= 20.0` cm), turn the alarm buzzer **OFF** by calling `self.set_buzzer(False)`.

> **Reminder:** Once you complete Functional Block #3, **COMMIT** your changes before moving on to Functional Block #4.

---

### Functional Block #4 – Silence the Collision Alarm

**Signature:** `ProximityCollisionAlarm.stop_alarm(self) -> None`

**What to implement:**

- Read the state of the silence pushbutton.
- If the pushbutton is **pressed**, turn the alarm buzzer **OFF** by calling `self.set_buzzer(False)`.
- If the pushbutton is **not pressed**, do nothing and leave the alarm buzzer and `self.alarm_on` unchanged.
- Ensure `cleanup(self) -> None` turns off the buzzer and releases all GPIO resources.

> **Reminder:** Once you complete Functional Block #4, **COMMIT** your changes before moving on to Functional Block #5.

---

### Functional Block #5 – Live Execution Loop (`main.py`)

**Entry Point:** `main()` in `main.py`

**What to implement:**

- Continuously run the *ProximityCollisionAlarm* control cycle: update the collision alarm based on obstacle distance, check the silence pushbutton, and print the current alarm status.

> **Reminder:** Once you complete Functional Block #5, **COMMIT** and **PUSH** your changes to complete the task.
