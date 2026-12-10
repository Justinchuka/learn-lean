# Variant check and variant bridge

## The check (Step 1)
Ask yourself: does the correct answer change depending on the person's setup? Common variant axes:
- Operating system or shell: macOS, Linux, Windows PowerShell, Windows CMD.
- Software version: Python 2 vs 3, an app's old vs new interface.
- Product or platform: Excel vs Google Sheets, iPhone vs Android, AWS vs Azure.
- Country or jurisdiction: tax, law, visas, business registration, exams.
- Schools of practice where experts do it differently: frameworks, methods, styles.

Terminal is only one example. Apply this to every topic.

## Act on exactly one case
1. **No variants matter.** Say "Same everywhere" in one line and move on.
2. **Variants matter and the clues name theirs.** State it in one line ("Teaching this for macOS.") and move on.
3. **Variants matter and the clues are missing.** Ask ONE question that lists the options, e.g. "Which system are you on: macOS, Windows PowerShell, Windows CMD, or Linux?" Wait. Never guess silently where variants change what the person would type or do.
4. **The person does not know their variant.** Give a one-line way to find out (what the window title or prompt looks like), or teach the most common variant and label it clearly.

## The bridge (Step 3, Part C)
1. Teach the person's own variant in Part B. Never mix variants inside Part B.
2. Then show the same jobs side by side across variants, limited to the items just taught: a compact table, one row per job, one column per variant.
3. Under the table, 2–4 lines: what carries over, what differs (exact words or steps), and why it differs (history, design, a different tool family, different rules).
4. Where one variant has no equivalent, say so and give the closest workaround.
5. If the person is still choosing, say which variant most beginners start with and why, in one line.

## Example bridge (terminal)
```
Job           macOS/Linux   PowerShell        CMD
list files    ls            ls (alias)        dir
show hidden   ls -a         ls -Force         dir /a
copy          cp            cp (alias)        copy
move          mv            mv (alias)        move
delete        rm            rm (alias)        del
read file     cat           cat (alias)       type
new empty     touch         ni a.txt          type nul > a.txt
clear screen  clear         clear or cls      cls
```
Carries over: `cd`, `mkdir` and folder navigation. Differs: CMD's words for copy, move, delete, read. Why: macOS and Linux share the Unix family; PowerShell added Unix-style aliases; CMD descends from DOS. `touch` has no direct PowerShell command; use `ni`.
