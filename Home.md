# Local Python Code Protector

Welcome to the **Local Python Code Protector** wiki! This page provides comprehensive documentation and guidance on how to use the **Local Python Code Protector Script** to protect and secure your Python code through advanced encryption and obfuscation techniques.

---

**Version:** 1.2  
© 2024 αβ.net (alphabetanet.com) - **Alpha Beta Network**. All Rights Reserved.

---

## Introduction

The **Local Python Code Protector Script** is a powerful command-line tool designed to provide **source code protection** and **secure code sharing** for Python scripts. It allows developers to obfuscate their Python code, making it more difficult for others to understand or reverse-engineer. This script supports both Python source files (`.py`) and compiled Python files (`.pyc`), offering flexible options for code obfuscation and encryption.

**Key features of the script include:**

- **Code Obfuscation and Encryption**: Implements multi-level protection with dynamic encryption and obfuscation techniques.
- **Device-Specific Restrictions**: Allows restricting code execution to specific devices based on hardware IDs.
- **Expiration Date Settings**: Enables setting an expiration date after which the code will not run.
- **Cross-Platform Compatibility**: Works on Windows, macOS, Linux/Unix, and other operating systems where Python 3.6+ is installed.
- **No Internet Connection Required**: The protected code runs locally without needing an internet connection.

This tool is ideal for developers who need to protect their Python code when sharing it with clients, colleagues, or deploying it on servers, ensuring **Python code security best practices** are upheld.

This script is part of the Alpha Beta Network's suite of [**Python code protection tools**](https://αβ.net/local-python-code-protector.html), designed to facilitate [**secure code sharing**](https://αβ.net/) and enhance [**source code protection**](https://αβ.net/). For more information and to download the latest version, visit the [**Local Python Code Protector page**](https://αβ.net/local-python-code-protector.html) on our official website.
---

## Key Features

- **Secure Code Sharing**: Utilize advanced encryption and obfuscation methods to protect your Python code during transfer, ensuring **secure code sharing**.
- **Source Code Protection**: Prevent unauthorized access to your code with multi-level protection mechanisms, enhancing **source code protection**.
- **Device-Specific Restrictions**: Restrict code execution to specific devices using hardware IDs, adding an extra layer of security.
- **Expiration Date Settings**: Set an expiration date for your code, after which it will no longer execute.
- **Cross-Platform Compatibility**: Maintain cross-platform functionality; the protected Python scripts can be executed on any operating system (Windows, macOS, Linux/Unix, and others) where Python 3.6+ is installed.
- **No Internet Connection Required**: Protect and run your code without requiring an internet connection, ensuring **Python secure code transfer**.

---

## How It Works

The **Local Python Code Protector Script** provides the following main functionalities:

1. **Obfuscate Python Source Files**: Protect Python source files (`.py`) by applying multi-level encryption and obfuscation techniques.

2. **Obfuscate Compiled Python Files**: Protect previously compiled Python files (`.pyc`) using a unique recompilation technology that enhances their security.

3. **Restrict Code Execution**: Limit code execution to specific devices using hardware IDs (HWIDs).

4. **Set Expiration Dates**: Define an expiration date after which the code will not run.

5. **Add Custom Messages**: Include custom messages to be displayed when the protected code is executed.

---

## Getting Started

### Prerequisites

- **Python 3.6+** installed on your system.

### Installation

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/alphabetanetcom/local-python-code-protector.git

cd local-python-code-protector
```

Alternatively, download the `local_python_code_protector.py` script directly to your local machine.

#### Installing Required Packages

The script requires the following Python packages:

- **requests**
- **psutil**
- **cryptography**
- **decompyle3**
- **xdis**
- **astor**

Install them using `pip`:

```bash
pip install requests psutil cryptography decompyle3 xdis astor
```

Ensure that you are using the correct version of `pip` associated with your Python 3 installation. If you are using a virtual environment, activate it before installing the packages.

---

## Usage

The **Local Python Code Protector Script** provides the following main functionalities:

- **Obfuscating Python Source Files**
- **Obfuscating Compiled Python Files**
- **Restricting Code Execution to Specific Devices**
- **Setting an Expiration Date**
- **Adding Custom Messages**

### Obfuscating Python Source Files

Obfuscate and protect Python source files (`.py`) by applying multi-level encryption and obfuscation techniques.

**Command Syntax**

```bash
python local_python_code_protector.py -f FILE_PATH [OPTIONS]
```

**Description of Parameters**

- `-f FILE_PATH` or `--file FILE_PATH`: **(Required)** Specifies the path to the Python source file (`.py`) to protect.
- `-d DEVICES` or `--device DEVICES`: *(Optional)* A comma-separated list of hardware IDs (HWIDs) to restrict the code execution to specific devices.
- `-e DATE` or `--expiration DATE`: *(Optional)* Sets an expiration date in `YYYY-MM-DD` format, after which the code will not run.
- `-m MESSAGE` or `--message MESSAGE`: *(Optional)* A custom message to display when the protected code is executed.

**Example**

```bash
python local_python_code_protector.py -f my_script.py
```

### Obfuscating Compiled Python Files

Protect previously compiled Python files (`.pyc`) using a unique recompilation technology that enhances their security.

**Command Syntax**

```bash
python local_python_code_protector.py -f FILE_PATH [OPTIONS]
```

**Note:** The parameters are the same as for source files.

**Example**

```bash
python local_python_code_protector.py -f my_script.pyc
```

---

## Additional Features

### Restricting Code Execution to Specific Devices

You can restrict the execution of the protected code to specific devices by specifying their hardware IDs (HWIDs). Only devices with the listed HWIDs will be able to run the code.

**Parameter**

- `-d DEVICES` or `--device DEVICES`: A comma-separated list of HWIDs.

**Example**

```bash
python local_python_code_protector.py -f my_script.py -d 123456789012345678,987654321098765432
```

### Setting an Expiration Date

Set an expiration date for the protected code. After this date, the code will refuse to run.

**Parameter**

- `-e DATE` or `--expiration DATE`: The expiration date in `YYYY-MM-DD` format.

**Example**

```bash
python local_python_code_protector.py -f my_script.py -e 2024-01-01
```

### Adding Custom Messages

Add a custom message that will be displayed when the protected code is executed. This could be a disclaimer or any pertinent information.

**Parameter**

- `-m MESSAGE` or `--message MESSAGE`: The custom message text.

**Example**

```bash
python local_python_code_protector.py -f my_script.py -m "This is a licensed instance. Unauthorized use is prohibited."
```

---

## Usage Examples

### Basic Obfuscation of a Source File

Obfuscate a Python source file without any additional restrictions.

**Command**

```bash
python local_python_code_protector.py -f my_script.py
```

**Output**

- The protected file will be saved in the `Local_Protected` directory as a compiled `.pyc` file.

### Obfuscation with Device Restrictions

Restrict the execution of the protected code to specific devices.

**Command**

```bash
python local_python_code_protector.py -f my_script.py -d 123456789012345678,987654321098765432
```

**Notes**

- Replace the numbers with the actual HWIDs of the devices.
- Only the devices with the specified HWIDs can execute the protected code.

### Obfuscation with Expiration Date

Set an expiration date for the protected code.

**Command**

```bash
python local_python_code_protector.py -f my_script.py -e 2024-01-01
```

**Notes**

- After January 1, 2024, the code will not run.

### Obfuscation with All Features

Combine device restrictions, expiration date, and a custom message.

**Command**

```bash
python local_python_code_protector.py -f my_script.py -d 123456789012345678 -e 2024-01-01 -m "License valid until 2024-01-01."
```

**Notes**

- The code will only run on the device with HWID `123456789012345678` and before January 1, 2024.
- Upon execution, the message "License valid until 2024-01-01." will be displayed.

---

## Generating Hardware IDs

To restrict code execution to specific devices, you need to obtain the hardware IDs (HWIDs) of those devices. Use the `system_hardware_id_generator.py` script to generate the HWID.

**Usage:**

1. **Run the script on the target device:**

   ```bash
   python system_hardware_id_generator.py
   ```

2. **The script will display the HWID:**

   ```bash
   Your Hardware ID (HWID) is: 123456789012345678
   ```

3. **Use this HWID with the `-d` or `--device` parameter when obfuscating your code.**

---

## Recommendations and Best Practices

- **Add Multiple Protection Layers**: To enhance security, you can obfuscate the already protected code again using the script.

  ```bash
  python local_python_code_protector.py -f Local_Protected/my_script.pyc
  ```

- **Use Latest Python Versions**: If possible, use the latest Python versions for which decompilers are not readily available.

- **Utilize Virtual Environments**: Create virtual environments for different Python versions to generate protected versions compatible with various Python installations.

- **Combine with Cloud Protection**: For more robust protection, consider using cloud-based solutions like our [**Secure Python Code Manager**](https://αβ.net/secure-python-code-manager.html) and [**Python Obfuscator Online**](https://obfuscator.αβ.net), which offer advanced capabilities for [**code obfuscation in Python**](https://αβ.net/secure-python-code-manager.html) and [**Python secure code transfer**](https://αβ.net/secure-python-code-manager.html).

---

## Security and Best Practices

By implementing **Python secure code transfer** protocols, the **Alpha Beta Network** strives to keep code better protected during transmission. This commitment to security extends to various aspects of the platform, aiming to improve **Python code security best practices**.

While no system can guarantee absolute security, the **Local Python Code Protector Script** represents an effort to empower developers to share their code with increased confidence, significantly enhancing security with new solutions that we implement.

By leveraging our [**Python code protection tools**](https://αβ.net/local-python-code-protector.html), you adhere to [**Python code security best practices**](https://αβ.net/), ensuring your code remains secure during [**Python secure code transfer**](https://αβ.net/secure-python-code-manager.html).

The **Local Python Code Protector Script** can also be effectively used to further protect licensed source code files created by the Alpha Beta Network cloud platform (more advanced and flexible source code protection solutions such as [**Python Obfuscator Online**](https://obfuscator.αβ.net/) and [**Secure Python Code Manager Script**](https://github.com/alphabetanetcom/secure-python-code-manager)).

---

## Application Areas

The **Local Python Code Protector Script** can be effectively applied in the following areas:

- **Secure Code Sharing**: Safely share Python code with clients or customers by implementing advanced [**Python code protection tools**](https://αβ.net/), facilitating [**secure code sharing**](https://αβ.net/) for sales or rentals.

- **Collaborative Development**: Share code securely with colleagues or team members without exposing the source code.

- **Testing and Verification**: Provide intermediate versions for verification and testing, including fixing bugs and adding new functionality using seamless code updates.

- **Intellectual Property Protection**: Maintain control over your code to prevent unauthorized usage or copying, preserving your **intellectual property**.

- **Server Infrastructure Management**: Securely deploy and run **protected Python scripts** on rented servers (both virtual and physical), ensuring code confidentiality from both datacenter providers and end clients. This enables safe automation and configuration of client servers while protecting your proprietary code and implementation details.

---

## Licensing

This project is currently in **Beta Testing** and available for free.

**License Agreement**

© 2024 αβ.net (alphabetanet.com) - **Alpha Beta Network**. All Rights Reserved.

For detailed license information, please refer to the [LICENSE.md](https://github.com/alphabetanetcom/local-python-code-protector/blob/main/LICENSE.md) file.

---

## Contact Information

If you experience issues or have questions not covered in this documentation, please contact the **Alpha Beta Network Research Team**.

- **Website:** [https://alphabetanet.com](https://alphabetanet.com/) | [https://αβ.net](https://αβ.net)

- **Official Telegram Channel:** [https://t.me/alphabetanetcom](https://t.me/alphabetanetcom)

Stay connected to receive updates, provide feedback, and get early access to extended functionality.

---

**Keywords:** secure code sharing, source code protection, python code, code obfuscation in python, python code encryption, share python code securely, python code protection tools, python secure code transfer, code security best practices, cross-platform compatibility, python programming, protect python code, encrypt code before sharing.

---

## Appendix A: Installation of Required Packages

The `local_python_code_protector.py` script requires the following Python packages:

- **requests**
- **psutil**
- **cryptography**
- **decompyle3**
- **xdis**
- **astor**

**Installing Packages with pip**

You can install these packages using the following command:

```bash
pip install requests psutil cryptography decompyle3 xdis astor
```

Ensure that you are using the correct version of `pip` associated with your Python 3 installation. If you are working within a virtual environment, activate it before installing the packages.

---

## Appendix B: Generating Hardware IDs

To restrict code execution to specific devices, you need to obtain the hardware IDs (HWIDs) of those devices. Use the `system_hardware_id_generator.py` script to generate the HWID.

**Usage:**

1. **Run the script on the target device:**

   ```bash
   python system_hardware_id_generator.py
   ```

2. **The script will display the HWID:**

   ```bash
   Your Hardware ID (HWID) is: 123456789012345678
   ```

3. **Use this HWID with the `-d` or `--device` parameter when obfuscating your code.

---

## Appendix C: Real-World Example - Universal Python Module with Multi-Version Compatibility

In this appendix, we present a **real-world example** of applying the **Local Python Code Protector Script** to create a **secure, cross-platform, and multi-version compatible Python module**.

### C.1 Overview

The file `system_hardware_id_generator.pyz` is a universal Python module that encapsulates multiple protected `.pyc` files, each corresponding to a different Python version. It is optimized for **cross-platform** and **multi-version compatibility**, automatically detecting the current Python interpreter version and executing the appropriate protected module.

**Key Features:**

- **Automatic Python Version Detection**: The module determines the current Python interpreter version at runtime.
- **Version-Specific Execution**: Executes the protected `.pyc` file corresponding to the detected Python version.
- **Cross-Platform Compatibility**: Runs seamlessly on Windows, macOS, Linux/Unix, and other operating systems.

### C.2 Construction of the Universal Module

#### C.2.1 Protected `.pyc` Files

Eight protected `.pyc` files were generated for different Python versions using the **Local Python Code Protector Script**. The protection process was applied **twice** to each file to strengthen the security.

**Protected files:**

- `system_hardware_id_generator_python36.pyc` (Python 3.6)
- `system_hardware_id_generator_python37.pyc` (Python 3.7)
- `system_hardware_id_generator_python38.pyc` (Python 3.8)
- `system_hardware_id_generator_python39.pyc` (Python 3.9)
- `system_hardware_id_generator_python310.pyc` (Python 3.10)
- `system_hardware_id_generator_python311.pyc` (Python 3.11)
- `system_hardware_id_generator_python312.pyc` (Python 3.12)
- `system_hardware_id_generator_python313.pyc` (Python 3.13)

#### C.2.2 Multi-Version PYZ Builder

The integration of these files into a single `.pyz` archive was achieved using the **Multi-Version PYZ Builder**, a software solution that leverages Alpha Beta Network technologies.

**Key Features:**

- **Automatic Python Version Detection**: The module determines the current Python interpreter version at runtime.
- **Version-Specific Execution**: Executes the protected `.pyc` file corresponding to the detected Python version.
- **Cross-Platform Compatibility**: Runs seamlessly on Windows, macOS, Linux/Unix, and other operating systems.

### C.3 Using the Universal Module

**To generate the Hardware ID (HWID) on any supported platform:**

1. **Execute the `.pyz` file:**

   ```bash
   python system_hardware_id_generator.pyz
   ```

2. **The module will display the HWID:**

   ```bash
   Your Hardware ID (HWID) is: 123456789012345678
   ```

**Notes:**

- Ensures **secure code execution** without exposing the original source code.
- Compatible with multiple Python versions, making it an ideal solution for environments with varied Python installations.

### C.4 Building Your Own Universal Module

To create a similar universal Python module for your protected scripts:

1. **Protect Your Scripts**: Use the **Local Python Code Protector Script** to obfuscate your `.py` files for each Python version you wish to support.

2. **Use Multi-Version PYZ Builder**: Integrate the protected `.pyc` files into a single `.pyz` archive using the **Multi-Version PYZ Builder**.

For detailed instructions and to download the tool, visit the [**Multi-Version PYZ Builder**](https://αβ.net/multi-version-pyz-builder.html) page on our website.

3. **Distribute the `.pyz` File**: Share the universal `.pyz` file with your users, ensuring they can run it on their platform and Python version without additional configurations.

**Benefits:**

- Combines the strengths of **code obfuscation**, **encryption**, and **secure code sharing**.
- Facilitates **cross-platform** and **multi-version** support, enhancing user experience.
- Aligns with **Python code security best practices** by minimizing exposure of sensitive code.

### C.5 Conclusion

The use of a universal `.pyz` file exemplifies advanced techniques in **source code protection** and **secure code sharing**. By leveraging the **Local Python Code Protector Script** and the **Multi-Version PYZ Builder**, developers can create robust, secure, and versatile Python modules suitable for distribution across diverse environments.

---

For more information about our Alpha Beta Network project, please visit [αβ.net](https://αβ.net).

---
For more tools and resources on Python code protection and optimization, explore our [**Python Code Protection Tools**](https://αβ.net/) and [**Python Obfuscator Online**](https://obfuscator.αβ.net) services.

© 2024 αβ.net (alphabetanet.com) - **Alpha Beta Network**. All Rights Reserved.