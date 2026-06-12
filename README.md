# OverTheWire Bandit Solutions
A technical logbook tracking my journey through the OverTheWire Bandit wargame, focusing on fundamental Linux administration, directory traversal, and command-line security auditing.

---

## Level 0 to Level 1
* Objective: Find the hidden password flag to access the bandit1 user account.
* Clue: The password is saved inside a file named readme located directly in the home directory.
* Commands Used:
  ls
  cat readme
* Key Concept: Utilizing ls (List) to discover files in a directory tree and cat (Concatenate) to read raw data streams directly to standard output.
* Access Flag Captured: ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

---

## Level 1 to Level 2
* Objective: Breach the next layer by extracting the password flag for bandit2.
* Clue: The password is saved inside a file named - (a single dash/hyphen) in the home directory.
* Commands Used:
  ls
  cat ./-
* Key Concept: Bypassing Linux shell syntax traps. Because a standalone dash (-) represents Standard Input to the terminal, you must use an explicit relative path reference (./-) to force the filesystem to treat the character as a literal filename.
* Access Flag Captured: 263JGJPfgU6LtdEvgfWU1XP5yac29mFx

---

## Level 2 to Level 3
* Objective: Escalate privileges to the bandit3 user space.
* Clue: The password is saved inside a file named --spaces in this filename-- in the home directory.
* Commands Used:
  ls
  cat "./--spaces in this filename--"
* Key Concept: Handling compound formatting traps. To prevent the terminal from misinterpreting multiple arguments or failing on leading hyphen options, wrap the filename in double quotes to bind the whitespace and prefix it with a relative path constraint (./).
* Access Flag Captured: MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

---

## Level 3 to Level 4
* Objective: Locate the password flag to breach bandit4.
* Clue: The password is saved inside a hidden file hidden deep within the inhere directory.
* Commands Used:
  cd inhere
  ls -a
  cat ...Hiding-From-You
* Key Concept: Discovering hidden directory structures using advanced flags. Files prefixed with a leading period (.) are classified as hidden files (dotfiles) in Unix-like environments and are omitted from standard directory listings. Use ls -a (all) to override this attribute.
* Access Flag Captured: 2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

---

## Level 4 to Level 5
* Objective: Locate the password flag to breach bandit5.
* Clue: The password is saved inside a human-readable file located within the inhere directory.
* Commands Used:
  cd inhere
  file ./*
  cat ./-file07
* Key Concept: Data type identification. Linux does not natively enforce file extensions to determine data composition. The file utility allows us to inspect internal structures to find plain ASCII text among unreadable compiled binary data.
* Access Flag Captured: 4oQYVPkxZOOE0O5pTW81FB8j8lXxGUQw

---

## Level 5 to Level 6
* Objective: Locate the password flag hidden across multiple subdirectories to breach bandit6.
* Clue: The target file is human-readable, exactly 1033 bytes in size, and not executable.
* Commands Used:
  cd inhere
  find . -type f -size 1033c
  cat ./maybehere07/.file2
* Key Concept: Leveraging advanced metadata attributes with the find command. By specifying file type restrictions (-type f) and exact byte counts (-size 1033c), the engine instantly scales past nested directory structures to extract matching data footprints.
* Access Flag Captured: HWasnPhtq9AVKe0dmk45nxy20cvUa6EG

---

## Level 6 to Level 7
* Objective: Locate the password flag hidden somewhere on the server.
* Clue: The file belongs to user bandit7, group bandit6, and is exactly 33 bytes in size.
* Commands Used:
  In progress...
* Key Concept: Global file system discovery starting from the absolute root directory (/) utilizing ownership flags and error handling redirection.
* Access Flag Captured: Pending Extraction