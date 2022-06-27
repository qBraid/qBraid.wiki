## 1. Install/upgrade venv packages in Lab
Login to <https://lab.qbraid.com>, install the current `qBraid-SDK` environment if it not already, and open Terminal. Make sure that qBraid Quantum Jobs are disabled in the SDK environment using the qBraid CLI:

```shell
qbraid jobs disable -n qbraid_sdk
```

Install/upgrade build dependencies in the base conda environment, clone latest version of the SDK into your working directory, and build its wheel/tarball:

```shell
pip install --upgrade pip setuptools build
git clone https://github.com/qBraid/qBraid.git
python -m build qBraid/
```

Change the environment's config value `include-system-site-packages` from `true` to `false` to ensure that that there are no conflicts or overlapping dependencies with globally installed packages:

```shell
sed -i 's/true/false/' /home/jovyan/.qbraid/environments/qbraid_sdk_9j9sjy/pyenv/pyvenv.cfg
```

Activate the SDK python virtual environment, upgrade pip and setupools, and perform package updgrade by pip installing the new wheel:

```shell
source /home/jovyan/.qbraid/environments/qbraid_sdk_9j9sjy/pyenv/bin/activate
pip install --upgrade pip setuptools
pip install qBraid/dist/qbraid-[version]-py3-none-any.whl
deactivate
```

Revert `include-system-site-packages` venv config value to `true`:

```shell
sed -i 's/false/true/' /home/jovyan/.qbraid/environments/qbraid_sdk_9j9sjy/pyenv/pyvenv.cfg
```

## 2. Copy updated environment to EFS

`ssh` into EC2 to access the EFS filesystem, and navigate to the global environment directory:

```shell
cd /filesystem/global/environments
```

Archive the existing SDK package directory by appending the old version number e.g. `x.y.z` to the end of the slug (make sure to remove the periods):

```shell
mv qbraid_sdk_9j9sjy qbraid_sdk_9j9sjy_[xyz]
```

If needed, you can check the version of the existing SDK package by inspecting its `_version.py` file:

```bash
cat qbraid_sdk_9j9sjy/pyenv/lib/python3.9/site-packages/qbraid/_version.py
```

Next, copy over the new SDK directory from your lab account environments directory to the global environments directory. You can use the `admin-threaded-copy.py` python script to speed up the process:

```shell
mkdir qbraid_sdk_9j9sjy
sudo python3 admin-threaded-copy.py /filesystem/home/[userdir]/.qbraid/environments/qbraid_sdk_9j9sjy /filesystem/global/environments/qbraid_sdk_9j9sjy
```

There are a few important things to note when carrying out the step above:

1. The copy script requires that the target directory already exists. So, as shown above, you must create the new empty slug directory *first*, before executing the copy script.

2. The script will fail if either of the source or target directory end with a forward-slash. In other words, each directory location should end with `qbraid_sdk_9j9sjy`, not `qbraid_sdk_9j9sjy/`.

3. If the email associated with your account is exampleuser@gmail.com, then the value `userdir` in the filepath above will be `exampleuser-40gmail-2ecom`. Notice how `@` is mapped to `-40`, And `.` is mapped to `-2e`. Similar mappings exist for a number of other values, so keep that in mind when specifying the directory associated with your account.

## 3. Verify successful update in Lab

Finally, navigate back to lab, uninstall and re-install the `qBraid-SDK` environment, activate the `qBraid-SDK` environment from the environment manager, open a new notebook with the `Python 3 [qBraid-SDK]` kernel, and verify that the imports work, and that the new version is as expected:

```python
import qbraid
qbraid.__version__
```
