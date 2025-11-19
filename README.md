# Proof of Concept: CVE-2025-48384

This repository contains a proof-of-concept (PoC) for CVE-2025-48384, a critical remote code execution vulnerability affecting Git. 
The vulnerability allows arbitrary code execution during a clone operation when the repository includes a specially crafted malicious submodule configuration.

---

## About CVE-2025-48384

CVE-2025-48384 is a vulnerability in Git related to how submodule paths, configuration files, and Git hooks are handled. 
By injecting a carriage return character (\r) into the `.gitmodules` file and manipulating the submodule's `core.worktree` path, an attacker can cause Git to place files into unintended directories.

When a victim clones a repository using:

Git automatically initializes and checks out submodules. 
In vulnerable Git versions, this process can be manipulated so that Git writes a malicious `post-checkout` hook into its own hooks directory. 
Git then automatically executes the hook, resulting in remote code execution.

### Vulnerable Versions

The following Git versions are vulnerable to CVE-2025-48384:

- Git versions **before 2.43.7**
- Git versions **before 2.44.4**
- Older maintenance branches containing Git 2.35.x through 2.42.x  
  (if unpatched at the time of the vulnerability disclosure)

Newer versions of Git contain patches that correctly validate submodule paths and prevent the exploit.

---

## How to Recreate the Demonstration

To reproduce this proof-of-concept in a controlled environment, you can clone this repository on a system running a vulnerable version of Git.

Use the following clone command:

git clone --recurse-submodules https://github.com/goopyGoop1/3020GitDemo.git


Cloning this repository with a vulnerable Git version will execute the proof-of-concept payload.  
Cloning it with a patched Git version will not trigger the exploit.

---

## Educational Use Notice

This project is provided strictly for educational and research purposes.  
It is intended to help students, security professionals, and developers understand how supply-chain vulnerabilities in Git can occur and how they can be mitigated.

Do not use this proof-of-concept against systems, users, or repositories that you do not own or control.  
Unauthorized exploitation is illegal and unethical.

