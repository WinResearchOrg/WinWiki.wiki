# BSOD
BSOD is a screen that appears when smtn bad happens on ur pc lol
## BSOD stop codes<sup>[[1]](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2#):
| Hex code | Stop code | Meaning |
| -------- | --------- | ------- |
| 0x00000001 | APC_INDEX_MISMATCH | The most common cause of this bug check is when a file system or driver has a mismatched sequence of calls to disable and re-enable APCs. The key data item is the Thread >CombinedApcDisable field. The CombinedApcDisable field consists of two separate 16-bit fields: SpecialApcDisable and KernelApcDisable. A negative value of either field indicates that a driver has disabled special or normal APCs (respectively) without re-enabling them. A positive value indicates that a driver has enabled special or normal APCs too many times. |
| 0x00000002 | DEVICE_QUEUE_NOT_BUSY |  |
| 0x00000003 | INVALID_AFFINITY_SET | This bug check appears very infrequently. |
| 0x00000004 | INVALID_DATA_ACCESS_TRAP | It indicates an incorrect data access trap. This bug check appears very infrequently. |
| 0x00000005 | INVALID_PROCESS_ATTACH_ATTEMPT | This generally indicates that the thread was attached to a process in a situation where that is not allowed. For example, this bug check could occur if KeAttachProcess was called when the thread was already attached to a process (which is illegal), or if the thread returned from certain function calls in an attached state (which is invalid). This bug check appears very infrequently.

Incomplete list. Please complete it from the source.
