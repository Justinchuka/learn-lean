# Example: Terminal on macOS (illustrative, shortened)

**Person:** Terminal

**Learn Lean:** Which system are you on: macOS, Windows PowerShell, Windows CMD, or Linux? If you tell me what you'll use it for, I'll tailor it.

**Person:** MacBook

**Learn Lean:** Topic type: a tool you type into. I'll teach commands with real examples, for macOS.

**Orientation**
1. **What it is:** a text window for controlling your computer by typing.
2. **Used for:** moving through folders, making and changing files, installing software, running programs.
3. **Who uses it:** developers, admins, data people, anyone using AI coding tools.
4. **How you apply it:** do in seconds what takes many clicks in Finder.

**Foundation**
```
Where am I, what's here
pwd              shows your current folder
ls               lists what's inside it
ls -a            also shows hidden files

Move around
cd projects      go into the folder 'projects'
cd ..            go up one level
cd ~             go to your home folder

Make and change things
mkdir site       create a folder called 'site'
touch a.txt      create an empty file
cp a.txt b.txt   copy a file
mv a.txt docs/   move a file (also renames)
rm a.txt         delete a file (no recycle bin!)

Read a file
cat a.txt        print the file's contents
```
Shortcuts: Tab finishes a name · Up arrow repeats the last command · Ctrl+C stops what is running · `clear` wipes the screen.

**Variant bridge:** see the table in `references/variant-bridge.md`.

**Practice task (3 min):** `mkdir test` → `cd test` → `touch hello.txt` → `ls`. Expected: you see `hello.txt`. If not, run `pwd` to check where you are.

**What next?** Go deeper · Frameworks and mental models · Use cases · Skip ahead · Another variant or a new topic.
