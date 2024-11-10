**Author:**  Claudia Zendejas-Morales (@clausia), [https://github.com/Supercabb](https://github.com/Supercabb)  
**License:** MIT  
**LILY QML 2024 - Leon Kaiser**

---

# `Reader` Class Description

The `Reader` class is designed to manage file operations and ensure data consistency within the LILY-QML project. It handles tasks such as verifying the existence of required files, managing log files, and checking the consistency of JSON data files.

## Constructor (`__init__`)

- **Purpose:** Initializes the `Reader` class by setting up the working directory and configuring the logging system.
- **Parameters:**
  - `working_directory` (str): The path to the directory where files and logs will be managed. Defaults to `'var'`.
- **Key Attributes:**
  - `self.logger`: The logger object for logging messages.
  - `self.working_directory`: The directory where files are stored.
- **Operations:**
  - Calls the `checkLog()` method to set up logging.
- **Returns:** None.

## `fileCheck`

- **Purpose:** Verifies the existence of required files within the specified working directory.
- **Operations:**
  - Checks if the working directory exists.
  - Verifies the presence of essential files: `'train.json'`, `'config.json'`, and `'data.json'`.
  - Logs an error message if any files are missing.
- **Returns:**
  - Success message if all files are present.
  - Error message indicating missing files.

## `checkLog`

- **Purpose:** Manages the log file to ensure that logging is properly configured and up-to-date.
- **Operations:**
  - Reads the `'config.json'` file to get the current logfile name.
  - Checks if the logfile matches today's date.
  - If not, creates a new log file using `createLog()` and updates the configuration.
  - Sets up the logging configuration.
- **Error Handling:**
  - Logs an error if the configuration file is missing or improperly formatted.
- **Returns:** None.

## `createLog`

- **Purpose:** Creates a new logfile based on the current date and updates the configuration file.
- **Parameters:**
  - `log_name` (str, optional): Custom name for the logfile. Defaults to today's date.
- **Operations:**
  - Generates a new log file named `'YYYY-MM-DD.log'`.
  - Initializes logging with the new logfile.
  - Updates `'config.json'` with the new logfile name.
- **Returns:** None.
- **Error Handling:**
  - Logs errors related to file access or permissions.

## `dataConsistency`

- **Purpose:** Checks the consistency and structure of the `'data.json'` file.
- **Operations:**
  - Opens and reads `'data.json'`.
  - Verifies the presence of required keys: `"qubits"`, `"depth"`, `"optimizers"`, `"optimizer_arguments"`, and `"matrices"`.
  - Checks that each optimizer in `"optimizers"` has corresponding arguments in `"optimizer_arguments"`.
  - Ensures that `"matrices"` contain data.
  - Logs warnings or errors based on the checks.
- **Returns:**
  - Success message if the data is consistent.
  - Error message if inconsistencies are found.
- **Error Handling:**
  - Handles `FileNotFoundError` and `json.JSONDecodeError`.

## `create_train_file`

- **Purpose:** Creates a new `'train.json'` file if it doesn't already exist.
- **Operations:**
  - Checks if `'train.json'` already exists.
  - If not, creates a new `'train.json'` with a creation timestamp.
  - Logs appropriate messages.
- **Returns:**
  - Error message if `'train.json'` already exists.
  - None on successful creation.

## `move_json_file`

- **Purpose:** Moves the `'train.json'` file to an `'archive'` directory, renaming it with a timestamp.
- **Operations:**
  - Checks if the `'archive'` directory exists; creates it if not.
  - Renames and moves `'train.json'` to the `'archive'` directory with a timestamped filename.
  - Logs success or error messages.
- **Returns:**
  - Error message if `'train.json'` is not found.
  - None on successful operation.
- **Error Handling:**
  - Handles `OSError` during file operations.

---

This class ensures that all necessary files are in place and correctly formatted, which is crucial for the stability and reliability of the LILY-QML project. It also maintains daily log files to help with debugging and tracking the application's behavior over time.
