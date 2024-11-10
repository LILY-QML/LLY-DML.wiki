**Project:** LILY-QML  
**Version:** 2.0.0 LLY-DML  
**Author:** Joan Pujol  
**Contact:** info@lilyqml.de  
**Website:** www.lilyqml.de  

LILY - Leon Kaiser
---

# `Qubit` Class Description

The `Qubit` class represents a single qubit within the LILY-QML project. It is designed to store and manage various properties associated with a qubit, such as its training matrix, actual distribution, loss function, and target state. This class provides methods to load and retrieve these properties, facilitating their use in quantum machine learning algorithms.

## Constructor (`__init__`)

- **Purpose:** Initializes a new instance of the `Qubit` class with a specified qubit number.
- **Parameters:**
  - `qubit_number` (int): The identifier number for the qubit.
- **Attributes Initialized:**
  - `self.qubit_number`: Stores the qubit's identifier number.
  - `self.loss_function`: Initialized to `None`; intended to store the loss function associated with the qubit.
  - `self.target_state`: Initialized to `None`; intended to store the target state of the qubit.
  - `self.training_matrix`: Initialized to `None`; intended to store the training matrix for the qubit.
  - `self.actual_distribution`: Initialized to `None`; intended to store the actual measurement distribution of the qubit.
- **Returns:** None.

## Methods

### `load_training_matrix(training_matrix)`

- **Purpose:** Assigns a training matrix to the qubit instance.
- **Parameters:**
  - `training_matrix`: The training matrix to be loaded into the qubit.
- **Returns:** None.

### `load_actual_distribution(actual_distribution)`

- **Purpose:** Assigns an actual measurement distribution to the qubit instance.
- **Parameters:**
  - `actual_distribution`: The actual distribution data to be loaded into the qubit.
- **Returns:** None.

### `read_training_matrix()`

- **Purpose:** Retrieves the training matrix from the qubit instance.
- **Parameters:** None.
- **Returns:**
  - The training matrix associated with the qubit.

### `read_actual_distribution()`

- **Purpose:** Retrieves the actual measurement distribution from the qubit instance.
- **Parameters:** None.
- **Returns:**
  - The actual distribution associated with the qubit.

### `load_function(loss_function)`

- **Purpose:** Assigns a loss function to the qubit instance.
- **Parameters:**
  - `loss_function`: The loss function to be loaded into the qubit.
- **Returns:** None.

### `load_target_state(target_state)`

- **Purpose:** Assigns a target state to the qubit instance.
- **Parameters:**
  - `target_state`: The target state to be loaded into the qubit.
- **Returns:** None.

### `read_function()`

- **Purpose:** Retrieves the loss function from the qubit instance.
- **Parameters:** None.
- **Returns:**
  - The loss function associated with the qubit.

### `read_target_state()`

- **Purpose:** Retrieves the target state from the qubit instance.
- **Parameters:** None.
- **Returns:**
  - The target state associated with the qubit.

### `read_qubit_number()`

- **Purpose:** Retrieves the qubit's identifier number.
- **Parameters:** None.
- **Returns:**
  - The qubit number.

---

This class serves as a fundamental component within the LILY-QML framework, providing essential methods to manage and access the data associated with individual qubits. By encapsulating the properties and behaviors of a qubit, it facilitates efficient manipulation and integration within quantum machine learning algorithms.
