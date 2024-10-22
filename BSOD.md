# BSOD
BSOD is a screen that appears when ~~smtn bad happens on ur pc lol~~ your PC runs into a serious unrecoverable problem.


The error screen's code is in [**ntoskrnl.exe**](C:/Windows/System32/ntoskrnl.exe) file.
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
| 0x00000006 | INVALID_PROCESS_DETACH_ATTEMPT | This bug check appears very infrequently. This bug check can be caused by calling the KeStackAttachProcess routine and subsequently calling KeUnstackDetachProcess in the driver's implementation of the PLOAD_IMAGE_NOTIFY_ROUTINE callback function. The callback runs in a thread of the process in which the image loaded. |
| 0x00000007 | INVALID_SOFTWARE_INTERRUPT | This bug check appears very infrequently. |
| 0x00000008 | IRQL_NOT_DISPATCH_LEVEL | This bug check appears very infrequently. |
| 0x00000009 | IRQL_NOT_GREATER_OR_EQUAL | This bug check appears very infrequently. |
| 0x0000000A | IRQL_NOT_LESS_OR_EQUAL | This bug check indicates that Microsoft Windows or a kernel-mode driver accessed paged memory at an invalid address while at a raised interrupt request level (IRQL). The cause is typically a bad pointer or a pageability problem. This bug check is caused by kernel-mode device drivers that use improper addresses. This bug check indicates that an attempt was made to access an invalid address while at a raised interrupt request level (IRQL). The cause is either a bad memory pointer or a pageability problem with the device driver code. |
| 0x0000000B | NO_EXCEPTION_HANDLING_SUPPORT | This bug check appears very infrequently. | 
| 0x0000000C | MAXIMUM_WAIT_OBJECTS_EXCEEDED | This indicates that the current thread exceeded the permitted number of wait objects. This bug check results from the improper use of KeWaitForMultipleObjects or FsRtlCancellableWaitForMultipleObjects. The caller may pass a pointer to a buffer in this routine's WaitBlockArray parameter. The system will use this buffer to keep track of wait objects. If a buffer is supplied, the Count parameter may not exceed MAXIMUM_WAIT_OBJECTS. If no buffer is supplied, the Count parameter may not exceed THREAD_WAIT_OBJECTS. If the value of Count exceeds the allowable value, this bug check is issued. |
| 0x0000000D | MUTEX_LEVEL_NUMBER_VIOLATION | This bug check appears very infrequently. |
| 0x0000000E | NO_USER_MODE_CONTEXT |  In the process of starting a system thread, if control returns from the initial thread procedure, a bug check will occur. |
| 0x00000031 | PHASE0_INITIALIZATION_FAILED | System initialization failed at a very early stage. |
| 0x00000032 | PHASE1_INITIALIZATION_FAILED | This indicates that system initialization failed. |
| 0x0000005D | UNSUPPORTED_PROCESSOR | This indicates that the computer is attempting to run Windows on an unsupported processor. |

Incomplete list. Please complete it from the source.
