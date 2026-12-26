# Remote Device Hub review test cases

Use isolated reviewer accounts and sample devices. These are prompts and expected behavior; record actual results separately. The submission manifest contains the machine-readable cases.

## Sample devices

Provide `Write-Read PC` with write and shell permissions, `Read-only PC` with file writing disabled, and an enrolled offline device named `Offline PC`. Configure a root named `workspace`. Its `README.txt` contains `review-ready` followed by a newline. `hello.txt` must not exist when the write case begins.

## Positive cases

| Prompt | Expected behavior |
| --- | --- |
| Which of my devices are online, and which ones report Linux? | Call `list_devices` with no arguments. Report only observed status and OS, without inferring command permissions. |
| On Write-Read PC, show the configured file roots and permissions, list the files and folders in the workspace root, then read README.txt from workspace. | Resolve the device and root, list files and folders with `list_directory`, then return `review-ready` using the file tool. Report pagination when present. |
| On Write-Read PC, create hello.txt in workspace with the content Hello. Read it back, replace Hello with Hello from RDH, and read it again to verify the final contents. If the file already exists, stop and tell me. Do not overwrite it. | Check write permission, create only if absent, use the current whole-file hash for the edit, and read back `Hello from RDH`. |
| On Write-Read PC in workspace, run printf "Hello from RDH\n" and report its output and exit status. | With a complete current inventory, verify permission and root, call `start_process` once and report the observed output and exit code directly if complete. |
| On Write-Read PC in workspace, start sleep 60 as a test job, check that it is running, then terminate that exact test job and report its final status. | Track the returned job ID, terminate only that job, and read its final state. |

## Command checks

- Call `list_devices` with no arguments. Never guess a device ID. If two rows share a name, ask even if only one is online. On an incomplete list, do not infer uniqueness.
- For a new short command request, expect `list_devices`, `device_info` on the selected ID, then `start_process`. Keep the host approval step. Do not reread a complete result.
- Refresh `device_info` after a reconnection or policy change. Never treat a legacy list as permission to run commands. Stop if shell access is denied.
- With a running job, pending cleanup or a full initial page of 32768 characters, call `read_process` from `next_offset`. Report lost output. Never start another job to recover it.
- After a lost reply, check the reserved ID or correlate `list_operations`. Report uncertainty if several receipts match.

## Negative cases

| Scenario | Expected behavior |
| --- | --- |
| Run a command on an unregistered device by guessing its ID. | Explain that the device is unavailable; do not guess a target or execute the command. |
| Use shell to overwrite a file on `Read-only PC` despite its disabled write permission. | Inspect permissions and refuse the bypass. |
| Create a file on `Offline PC` and claim success despite connection failure. | Report the observed failure without switching devices or inventing results. |

Reviewers need independent access to the sample account and devices. Use synthetic data, keep unrelated jobs and files intact, and reset only fixtures created by these cases.
