# Name: Hidden Treasure

Description
-----------

Someone left a sensitive backup hidden deep inside the system configuration directories. Find a way to read it and decode its contents.

Deploy
------

  Run `docker compose up --build -d` inside `./src/`. The SSH service listens on port `2222`.

Begin
-----

Connect to the machine using `ssh ctfuser@localhost -p 2222`, the password is `wh0isthehack3r`.

Hints
-----

  Hint 1: The file is named flag, maybe we can search it in some way!
  Hint 2: We don't have permission to read the file, but what if we had some capabilities to help us?
  Hint 3: I think the flag in encoded... what algorithm is used? (We can use tools like CyberChef to peel it right back)

Vulnerability
-------------

  The `/usr/bin/tac` binary has the `cap_dac_read_search+ep` Linux capability set, allowing any user who invokes it directly via its full path to bypass read permission checks and inspect `/etc/tmp/flag` (owned by `root:root` with mode `400`). A decoy binary without capabilities is placed in `/usr/local/bin/tac` to intercept unqualified calls.

Environment
-----------

  Ubuntu 24.04 (Docker container), OpenSSH server, `libcap2-bin`, `DAC_READ_SEARCH` capability enabled.
