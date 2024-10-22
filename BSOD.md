# BSOD
BSOD is a screen that appears when ~~smtn bad happens on ur pc lol~~ your PC runs into a serious unrecoverable problem.


The error screen's code is in [**ntoskrnl.exe**](file:///C:/Windows/System32/ntoskrnl.exe) file.
## Gallery
![BSoD_in_Windows_1 0](https://github.com/user-attachments/assets/19ad1446-00a6-489e-be9c-0ddbe009e78d)

The Windows 1.01 and 2.03 boot screens running on an incorrect DOS version, featuring random characters.


***

![Windows_NT_3 51_BSOD_ita](https://github.com/user-attachments/assets/6772d295-a55f-4776-b521-8b8e2f058d70)

The original Blue Screen of Death (here seen in the Italian edition of Windows NT 3.51) first appeared in Windows NT 3.1.
***
![Bsodwindows10](https://github.com/user-attachments/assets/7575b02b-43b6-482e-be01-4421cde26144)

Current BSOD, as seen in Windows 10 and Windows 11. Strangely, Windows 11's color is darker, but the QR code's bg is the same color as in 10:
![my-windows-11-gets-bsod-after-i-factory-resetted-v0-qj6htoifv7fb1](https://github.com/user-attachments/assets/606c897c-83e0-481c-b55a-48ec60da9be1)


## BSOD stop codes<sup>[[1]](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2#):
| Hex code | Stop code | Meaning |
| -------- | --------- | ------- |
| 0x00000001 | APC_INDEX_MISMATCH | The most common cause of this bug check is when a file system or driver has a mismatched sequence of calls to disable and re-enable APCs. The key data item is the Thread >CombinedApcDisable field. The CombinedApcDisable field consists of two separate 16-bit fields: SpecialApcDisable and KernelApcDisable. A negative value of either field indicates that a driver has disabled special or normal APCs (respectively) without re-enabling them. A positive value indicates that a driver has enabled special or normal APCs too many times. |
| 0x00000002 | DEVICE_QUEUE_NOT_BUSY |  |
| 0x00000003 | INVALID_AFFINITY_SET | This bug check appears very infrequently. |
| 0x00000004 | INVALID_DATA_ACCESS_TRAP | It indicates an incorrect data access trap. This bug check appears very infrequently. |
| 0x00000005 | INVALID_PROCESS_ATTACH_ATTEMPT | This generally indicates that the thread was attached to a process in a situation where that is not allowed. For example, this bug check could occur if KeAttachProcess was called when the thread was already attached to a process (which is illegal), or if the thread returned from certain function calls in an attached state (which is invalid). This bug check appears very infrequently. |

Incomplete list. Please complete it from the source.
