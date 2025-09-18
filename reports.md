
---

## 📑 `report.md`
```markdown
# Cybersecurity Project Report
## Project Title: Keylogger (For Learning)

### Objective
To build a simple keylogger that records keystrokes to demonstrate how keylogging works and why protecting against it is important.

### How It Works
- Uses the `pynput` library to listen for keystrokes.
- Each key press is logged with a timestamp into `keylog.txt`.
- Pressing `ESC` stops the keylogger.

### Tools Used
- Python 3.x
- pynput library

### Use Case
- Demonstrating how malware can capture keystrokes.
- Teaching students how to detect and prevent keyloggers.

### Advantages
- Simple and lightweight
- Shows real-time keystroke logging
- Great for beginner cybersecurity labs

### Limitations
- Works only on local machines
- No stealth features (visible console window)
- Must be run manually

### Ethical Considerations
- Only run on systems you own or have permission to test.
- Unauthorized use of keyloggers is illegal.

### Outcome
The project successfully recorded keystrokes, helping to demonstrate how sensitive data (like passwords) can be captured if keyloggers are installed on a system.
