# Secure File Deletion Documentation

## Introduction

The Secure File Deletion program is a command-line tool that securely deletes files matching specified criteria. It overwrites the file content multiple times using various algorithms to ensure that the data cannot be recovered.

## Usage

To use the Secure File Deletion program, follow the steps below:

1. Clone or download the program source code from the [Secure File Deletion GitHub repository](https://github.com/your-username/secure-file-deletion).
2. Compile the source code using a C# compiler.
3. Open a command prompt or terminal and navigate to the folder containing the compiled executable.
4. Execute the program with the desired parameters.

The general command syntax is as follows:
SecureFileDeletion.exe [-folder <folder>] [-timeLimit <timeLimit>] [-pattern <pattern>] [-excludeFiles <excludeFiles>]

### Parameters

The following parameters are available:

- `-folder <folder>`: Specifies the folder path where the files will be searched for. If not specified, the current working directory will be used.
- `-timeLimit <timeLimit>`: Specifies a time limit in minutes. Only files created within the specified time limit will be considered for deletion.
- `-pattern <pattern>`: Specifies a pattern to match in the file names. Only files with names containing the specified pattern will be considered for deletion.
- `-excludeFiles <excludeFiles>`: Specifies a comma-separated list of file names to exclude from deletion.

### Examples

Here are a few examples to demonstrate the usage of the Secure File Deletion program:

- Delete all files in the current working directory:
SecureFileDeletion.exe

- Delete files in a specific folder:
SecureFileDeletion.exe -folder "C:\Documents"

- Delete files created within the last 30 minutes:
SecureFileDeletion.exe -timeLimit 30

- Delete files with names containing "report" and "backup" (case-insensitive):
SecureFileDeletion.exe -pattern "report,backup"

- Delete files while excluding specific files from deletion:
SecureFileDeletion.exe -excludeFiles "important.txt,backup.zip"

## Security Measures

The Secure File Deletion program employs the following security measures to ensure the files are securely deleted:

1. **Multiple Overwrite Steps**: The program performs seven iterations of secure deletion steps to overwrite the file content.
2. **Random Data Overwrite**: The file content is overwritten with random data to eliminate any trace of the original content.
3. **Null Values Overwrite**: The file content is overwritten with null values to make recovery impossible.
4. **Zero Values Overwrite**: The file content is overwritten with zero values to prevent data reconstruction.
5. **Alternating Pattern Overwrite**: The file content is overwritten with an alternating pattern of 0xFF and 0x00 to obscure the original data.
6. **Encrypted Random Data Overwrite**: The file content is overwritten with random data encrypted using an encryption algorithm.

## Notes

- The program is provided as-is without any warranty. Use it at your own risk.
- Ensure that you have appropriate permissions to delete files in the specified folders.
- Take caution when specifying parameters to avoid unintended file deletions.

## Conclusion

The Secure File Deletion program provides a secure method to permanently delete files, ensuring that the data cannot be recovered. By following the usage instructions and understanding the security measures, you can confidently use the program to securely delete sensitive files.

For more information and the latest updates, please refer to the [Secure File Deletion GitHub repository](https://github.com/your-username/secure-file-deletion).

