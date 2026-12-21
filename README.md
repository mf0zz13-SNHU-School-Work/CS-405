# CS-405: Secure Coding

Coursework for CS-405 (Secure Coding) at Southern New Hampshire University, by Michael Foster. The course covers writing C/C++ code that resists common security flaws, and writing the policies, tests, and analysis that support it.

## What's in this repo

| Folder / file | Topic | What it shows |
|---|---|---|
| `CS 405 Security Policy_ProjectOne_MichaelFoster.docx` | Project One: Green Pace Secure Development Policy | A secure development policy built around 10 core security principles and 10 C/C++ coding standards, with compliant and noncompliant examples, risk assessments, automated detection, and encryption and AAA policies. |
| `CS 405 M2 BufferOverflow code files/` | Buffer overflow | A C++ console program (Visual Studio) where oversized input could overwrite a neighboring `account_number` variable. The fix reads input with `std::cin.getline` into a fixed buffer and tells the user when the input exceeds the limit. Includes two Python scripts that print the demo input, one with the overflow payload and one without. |
| `CS 405 M2 SQLInjection code files/` | SQL injection | A C++ program using SQLite (`sqlite3.c` / `sqlite3.h` bundled) that runs queries against a `USERS` table. `run_query` checks the SQL and rejects queries containing always-true comparisons such as `1=1` or `2=2`, rather than only matching one specific string. |
| `Numeric_Overflow_Michael_Foster/` | Numeric overflow and underflow | Template functions `add_numbers` and `subtract_numbers` that check the type's limits before doing the math and return a success flag. They are tested across `char`, `wchar_t`, `short`, `int`, `long`, and `long long`. |
| `CS 405 Exceptions/` | Exception handling | A custom exception derived from `std::exception`, a standard `out_of_range` exception, divide-by-zero handling with `std::runtime_error`, and layered handlers in `main`. A short Word document explains the logic bug in the starter code's `do_division()`. |
| `CS 405 Module 5 encrypt/` | Encryption activity (working files) | The assignment guidelines, the starter code (`M5 Encryption`), and the working copy (`M5 Encryption - Michael`). |
| `CS 405 Module Five Encryption Submission/` | Encryption activity (submitted) | The finished XOR encryption program with file load and save, the input file, the encrypted and decrypted output files, and the process summary. |
| `Static Analysis Submission/` | Static analysis | A comparison of Cppcheck 2.23.0 and Visual Studio's built-in analysis on a deliberately flawed file: 27 Cppcheck results against 11 from Visual Studio, plus the problems both tools missed. Includes the Cppcheck XML report and a Visual Studio Error List screenshot. |
| `UnitTesting/` | Unit testing | A Google Test suite that checks `std::vector` behavior: add, resize, clear, erase, `reserve`, and the exceptions thrown by `at()` and by an oversized `reserve()`. Includes a short summary. |
| `Module Eight Journal_Michael Foster.docx` | Final reflection | A journal on applying a secure coding standard early, weighing risk against cost, zero trust, and rolling out the Green Pace policy. |

## Building and running

The code projects were built with Visual Studio (C++, x64 Debug). To run one:

1. Open the `.sln` or `.slnx` file in the project's folder in Visual Studio.
2. Build and run with Ctrl+F5.

`UnitTesting` uses Google Test from NuGet (`packages.config`). Visual Studio restores it on first build.

## What's not here

`.gitignore` leaves out build output (`x64/`, `Debug/`, `.exe`, `.obj`, `.pdb`), Visual Studio state (`.vs/`, `.ipch`, `.user`), NuGet packages, and `.zip` copies of the project folders. Opening a project in Visual Studio regenerates them.
