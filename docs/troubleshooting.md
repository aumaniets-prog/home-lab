# Problems and fixes

## The VM would not start

**Symptom:** VirtualBox stopped with `VERR_SVM_DISABLED`.

![VirtualBox error](../images/svm-disabled-error.png)

**Cause:** AMD-V, the CPU's virtualization support, was turned off in the BIOS.

**Fix:** set **SVM Mode** to Enabled in the BIOS. The VM started after that.

## `sudo` is not recognized

**Symptom:** after `sudo reboot`, the next command failed with
`The term 'sudo' is not recognized`.

**Cause:** the reboot closed the SSH session, so I was typing into Windows
PowerShell, not the server.

**Fix:** reconnect with SSH. I now check the prompt first: `PS C:\>` is Windows,
`andrii@srv1:~$` is the server.

## `apt update` did not install anything

**Symptom:** 60 packages were still waiting after I ran `sudo apt update` twice.

**Cause:** `update` only refreshes the package list.

**Fix:** `sudo apt upgrade -y` installs them. Afterwards `apt update` reported
`All packages are up to date`.

## `tee` seemed to hang

**Symptom:** `sudo tee /var/www/html/index.html` showed no output and never finished.

**Cause:** I had run `echo` and `tee` as two separate commands. Without a pipe,
`tee` waits for keyboard input.

**Fix:** `Ctrl+C`, then join them with a pipe: `echo "..." | sudo tee file`.
