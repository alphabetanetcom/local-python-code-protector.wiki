**Local Python Code Protector**

Welcome to the **Local Python Code Protector** wiki! This page provides
comprehensive documentation and guidance on how to use the **Local
Python Code Protector Script** to securely share and protect your Python
code using advanced code obfuscation and encryption techniques.

**Introduction**

The **Local Python Code Protector Script** is a command-line tool
designed to help developers achieve **secure code sharing** and **source
code protection** for Python scripts. It allows you to obfuscate and
encrypt your Python code, making it significantly more difficult for
unauthorized users to understand or reverse-engineer your scripts.
Whether you\'re distributing Python scripts to clients, collaborating
with colleagues, or deploying code on servers, the Local Python Code
Protector ensures that your intellectual property remains secure.

**Key Features**

-   **Code Obfuscation and Encryption**: Implements multi-level
    protection with dynamic encryption and code obfuscation in Python.

-   **Device-Specific Restrictions**: Restrict code execution to
    specific devices based on hardware IDs (HWIDs).

-   **Expiration Date Settings**: Set an expiration date after which the
    code will not run.

-   **Cross-Platform Compatibility**: Works on Windows, macOS,
    Linux/Unix, and other operating systems where Python 3.6+ is
    installed.

-   **No Internet Connection Required**: The protected code runs locally
    without needing an internet connection.

**How It Works**

1.  **Obfuscate Your Code**: Use the command-line tool to obfuscate and
    encrypt your Python scripts. You can obfuscate both source files
    (.py) and compiled files (.pyc).

2.  **Apply Restrictions**: Optionally, restrict code execution to
    specific devices using HWIDs, set an expiration date, and add custom
    messages.

3.  **Secure Distribution**: Share the protected code with clients or
    colleagues without exposing the original source code.

4.  **Execute Securely**: The protected code runs seamlessly on the
    user\'s machine, ensuring **Python code security** and **secure code
    sharing** without requiring an internet connection.

**Getting Started**

**Prerequisites**

-   **Python 3.6+** installed on your system.

-   Install required Python packages:

```bash

pip install requests psutil cryptography decompyle3 xdis astor
```
**Installation**

Clone the repository and navigate to the project directory:

```bash

git clone https://github.com/alphabetanetcom/local-python-code-protector.git

cd local-python-code-protector
```
Alternatively, download the local_python_code_protector.py script
directly to your local machine.

**Usage**

The Local Python Code Protector Script provides the following main
functionalities:

**Obfuscating Python Source Files**

Obfuscate and protect Python source files (.py) by applying multi-level
encryption and obfuscation techniques.**Command Syntax:**

```bash

python local_python_code_protector.py -f FILE_PATH [OPTIONS]
```
**Parameters:**

-   -f FILE_PATH or \--file FILE_PATH: **(Required)** Specifies the path
    to the Python source file (.py) to protect.

-   -d DEVICES or \--device DEVICES: *(Optional)* A comma-separated list
    of hardware IDs (HWIDs) to restrict the code execution to specific
    devices.

-   -e DATE or \--expiration DATE: *(Optional)* Sets an expiration date
    in YYYY-MM-DD format, after which the code will not run.

-   -m MESSAGE or \--message MESSAGE: *(Optional)* A custom message to
    display when the protected code is executed.

**Example:**

```bash

python local_python_code_protector.py -f my_script.py -d 123456789012345678 -e 2024-01-01 -m "License valid until 2024-01-01."
```
**Obfuscating Compiled Python Files**

Protect previously compiled Python files (.pyc) using unique
recompilation technology that enhances their security.

**Command Syntax:**

```bash

python local_python_code_protector.py -f FILE_PATH [OPTIONS]
```
**Note:** The parameters are the same as for source files.

**Additional Features**

**Restricting Code Execution to Specific Devices**

You can restrict the execution of the protected code to specific devices
by specifying their hardware IDs (HWIDs). Only devices with the listed
HWIDs will be able to run the code.

**Parameter:**

-   -d DEVICES or --device DEVICES: A comma-separated list of HWIDs.

**Example:**

```bash

python local_python_code_protector.py -f my_script.py -d 123456789012345678,987654321098765432
```
**Setting an Expiration Date**

Set an expiration date for the protected code. After this date, the code
will refuse to run.

**Parameter:**

-   -e DATE or \--expiration DATE: The expiration date
    in YYYY-MM-DD format.

**Example:**

```bash

python local_python_code_protector.py -f my_script.py -e 2024-01-01
```
**Adding Custom Messages**

Add a custom message that will be displayed when the protected code is
executed. This could be a disclaimer or pertinent information.

**Parameter:**

-   -m MESSAGE or \--message MESSAGE: The custom message text.

**Example:**

```bash

python local_python_code_protector.py -f my_script.py -m "This is a licensed instance. Unauthorized use is prohibited."
```
**Usage Examples**

**Basic Obfuscation of a Source File**

Obfuscate a Python source file without any additional restrictions.

**Command:**

```bash

python local_python_code_protector.py -f my_script.py
```
**Output:**

-   The protected file will be saved in the Local_Protected directory as
    a compiled .pyc file.

**Obfuscation with Device Restrictions**

Restrict the execution of the protected code to specific devices.

**Command:**

```bash

python local_python_code_protector.py -f my_script.py -d 123456789012345678,987654321098765432
```
**Obfuscation with Expiration Date**

Set an expiration date for the protected code.

**Command:**

```bash

python local_python_code_protector.py -f my_script.py -e 2024-01-01
```
**Obfuscation with All Features**

Combine device restrictions, expiration date, and a custom message.

**Command:**

```bash

python local_python_code_protector.py -f my_script.py -d 123456789012345678 -e 2024-01-01 -m "License valid until 2024-01-01."
```
**Notes:**

-   The code will only run on the device with
    HWID 123456789012345678 and before January 1, 2024.

-   Upon execution, the message \"License valid until 2024-01-01.\" will
    be displayed.

**Application Areas**

The Local Python Code Protector can be effectively applied in the
following areas:

-   **Commercial Distribution**: Safely share Python code with clients
    or customers, implementing **Python code protection tools** for
    sales or rentals.

-   **Collaborative Development**: Share code securely with colleagues
    or team members without exposing the source code.

-   **Testing and Verification**: Provide intermediate versions for
    verification and testing, including fixing bugs and adding new
    functionality.

-   **Intellectual Property Protection**: Maintain control over your
    code to prevent unauthorized usage or copying, preserving
    your **intellectual property**.

**Security and Best Practices**

By implementing **Python secure code transfer** protocols, the Local
Python Code Protector helps to keep code better protected during
transmission. This commitment to security extends to various aspects of
the tool, aiming to improve **Python code security best practices**.

While no system can guarantee absolute security, the Local Python Code
Protector represents an effort to empower developers to share their code
with increased confidence, significantly enhancing security with new
solutions that we implement.

**Recommendations and Best Practices**

-   **Add Multiple Protection Layers**: To enhance security, you can
    obfuscate the already protected code again using the script.

-   **Use Latest Python Versions**: If possible, use the latest Python
    versions for which decompilers are not readily available.

-   **Utilize Virtual Environments**: Create virtual environments for
    different Python versions to generate protected versions compatible
    with various Python installations.

-   **Combine with Cloud Protection**: For more robust protection,
    consider using cloud-based solutions like [Secure Python Code
    Manager](https://github.com/alphabetanetcom/secure-python-code-manager).

**Licensing**

This project is currently in **Beta Testing** and available for free.

**License Agreement**© 2024 αβ.net (alphabetanet.com) - Alpha Beta
Network. All Rights Reserved.

For detailed license information, please refer to
the [LICENSE.md](https://github.com/alphabetanetcom/local-python-code-protector/blob/main/LICENSE.md) file.

**Contact Information**

If you experience issues or have questions not covered in this
documentation, please contact the **Alpha Beta Network Research Team**.

-   **Website:** [https://alphabetanet.com](https://alphabetanet.com/) \| [https://αβ.net](https://xn--mxac.net/)

-   **Official Telegram Channel:** <https://t.me/alphabetanetcom>

Stay connected to receive updates, provide feedback, and get early
access to extended functionality.

------------------------------------------------------------------------

**Note:** This wiki page is intended to provide comprehensive
documentation for the Local Python Code Protector Script. For more
detailed explanations, examples, and additional resources, please refer
to
the [README.md](https://github.com/alphabetanetcom/local-python-code-protector/blob/main/README.md) file.

------------------------------------------------------------------------

**Keywords:** secure code sharing, source code protection, python code,
code obfuscation python, python code encryption, python secure code
transfer, code security best practices.

------------------------------------------------------------------------

