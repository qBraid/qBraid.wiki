#### AwsDevice supported gates

AWS simulators support all Amazon Braket gates, but QPU devices support a smaller subset. You can find the supported gates of a device in the device properties. The following shows an example with an IonQ device (see [docs](https://docs.aws.amazon.com/braket/latest/developerguide/braket-constructing-circuit.html?tag=local002-20#braket-gates)):

```python
# import the device module
from braket.aws import AwsDevice

device = AwsDevice("arn:aws:braket:us-east-1::device/qpu/ionq/Harmony")

# get device name
device_name = device.name
# show supportedQuantumOperations (supported gates for a device)
device_operations = device.properties.dict()['action']['braket.ir.openqasm.program']['supportedOperations']
print('Quantum Gates supported by {}:\n {}'.format(device_name, device_operations))
```
```python
Quantum Gates supported by the Harmony device:
 ['x', 'y', 'z', 'rx', 'ry', 'rz', 'h', 'cnot', 's', 'si', 't', 'ti', 'v', 'vi', 'xx', 'yy', 'zz', 'swap', 'i']
```

#### qBraid DeviceLikeWrapper runtime

When a supported quantum program is passed to a [`DeviceLikeWrapper.run`](https://github.com/qBraid/qBraid/blob/581f3d7801040b5979c095aa0b83a15794c3f842/qbraid/devices/device.py#L148) method, the first thing that happens is a call to [`DeviceLikeWrapper._compat_run_input`](https://github.com/qBraid/qBraid/blob/581f3d7801040b5979c095aa0b83a15794c3f842/qbraid/devices/device.py#L51). This method ensure that the type of the input quantum program is compatible with the quantum device it is being executed on. For example, when a program is submitted to the `AwsDeviceWrapper.run`, we [call the `self._compat_run_input`](https://github.com/qBraid/qBraid/blob/581f3d7801040b5979c095aa0b83a15794c3f842/qbraid/devices/aws/device.py#L234) method to check if the given program is an Amazon Braket circuit, and if not, we transpile it accordingly. After this, we basically then just call the normal `AwsDevice.run` method for the wrapped device, and return the result.

However, it is often the case that during the transpilation from cirq, qiskit, or any other package to Amazon Braket that exact gates used in the circuit may have changed. For example, a Braket unitary gate may have been substituted for a cirq or qiskit gate that did not have an equivalent in Braket. When this happens, the Amazon Braket circuit may contain gates not supported by the target backend, and if so, the `AwsDevice.run` will fail with an `InternalServiceException`. The following code illustrates this using the Unitary gate as an example, which is not supported gate set of the IonQ Aria-1 device:

```python
import numpy as np
from braket.aws import AwsDevice
from braket.circuits import Circuit, Instruction, gates

dim = 2
matrix = np.random.randn(dim, dim) + 1j * np.random.randn(dim, dim)
U, _ = np.linalg.qr(matrix)

circuit = Circuit(Instruction(gates.Unitary(U), 0))
device = AwsDevice("arn:aws:braket:us-east-1::device/qpu/ionq/Aria-1")
job = device.run(circuit, shots=100) # InternalServiceException
```

#### TODO

In this issue, we implement a function/method that is called after `_compat_run_input()` and before `AwsDevice.run()` that checks that the Amazon Braket circuit being submitted is composed only of gates that are supported by the target device. For each wrapped AwsDevice, you can get the supported gate set as shown in the example code above. Then, write a function that iterates through the amazon braket circuit, and substitutes unsupported gates with an equivalent construction of supported gates. For the scope of this issue, we are only concerned with AWS devices that fall under the `braket.ir.openqasm.program` type. This includes the IonQ devices, Rigetti devices, and OQC Lucy.

#### Implementation

There are a number of approaches that can be taken. Integration with third-party packages is not off the table, but we also want to keep the number of transpilations between different packages to a minimum, if we can, because each time we do one we have the potential of losing information about the circuit, and converting back always runs the risk of popping up new unsupported gates. That being said, here are some options:

- The transpiler already supports conversions to/from pytket. So integrating with the [pytket-extension(s)](https://cqcl.github.io/pytket-extensions/api/index.html) could be one approach.
- Build a native Amazon Braket function modeled after the [`qiskit.compiler.transpiler`](https://github.com/Qiskit/qiskit-terra/blob/c3b0afaab2a3e1331c6b99903a0fe02e8848ca15/qiskit/compiler/transpiler.py#L57) function. Amazon Braket only has ~38 different gates total, and because you know the supported gate sets of each of the devices ahead of time, you may be able to take some shortcuts by solving the most common mappings first, and leverage the qiskit implementation for edge cases.
- A third approach could be to leverage OpenQASM. Amazon Braket circuits can be converted to OpenQASM 3 strings, and that initial, automatic decomposition to the qasm gate set could be a strong first step. From there, you could leverage the qasm standard library to swap operations out programmatically, or simply parse the qasm code line-by-line.

There are many approaches, so pick whichever feels most logical. The method itself should be written into the `qbraid.devices.aws.AwsDeviceWrapper` class, take in an Amazon Braket circuit as argument, and return the compiled Amazon Braket circuit based on the supported gates of the underlying wrapped AwsDevice.