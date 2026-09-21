# lab4-1

## Objective

Create users, groups, and directories on dhcp01, then apply Linux file/directory permissions so that access matches specific rules for the Marketing and Management groups.

## Pre-requisite

- Access to dhcp01 as root or via sudo — see [[lab4|Lab04 - DHCP]] Step 3 for connecting (PuTTY or PowerShell SSH)

## Step 1: Become root

- `sudo -i`

## Step 2: Create the three users

- `useradd alice`
- `useradd bob`
- `useradd charlie`
- Set a password for each:
  - `passwd alice`
  - `passwd bob`
  - `passwd charlie`

## Step 3: Create the two groups

- `groupadd marketing`
- `groupadd management`

## Step 4: Assign users to groups

- Bob and Charlie → Marketing:
  - `usermod -aG marketing bob`
  - `usermod -aG marketing charlie`
- Alice → Management:
  - `usermod -aG management alice`
- ⚠️ Use `-aG` (append), not `-G` alone — plain `-G` **replaces** all of a user's existing groups instead of adding to them

## Step 5: Create the two directories

- `mkdir /marketing`
- `mkdir /management`

## Step 6: Set group ownership on the directories

- `chgrp marketing /marketing`
- `chgrp management /management`

## Step 7: Set directory permissions

- `chmod 750 /marketing`
- `chmod 750 /management`
- This gives: owner (root) = rwx, group = r-x (can list + enter, not create/delete files directly), other = no access at all

## Step 8: Create the files

- `touch /marketing/newproducts.txt`
- `touch /management/bobreview.txt`

## Step 9: Set ownership on newproducts.txt

- `chown bob:marketing /marketing/newproducts.txt`

## Step 10: Set permissions on newproducts.txt

- `chmod 640 /marketing/newproducts.txt`
- Result: owner (bob) = rw, group (marketing = bob + charlie) = r only, other (alice) = nothing
- This satisfies: only Marketing can view it; only Bob (the owner) can modify it

## Step 11: Set ownership on bobreview.txt

- `chown alice:management /management/bobreview.txt`

## Step 12: Set permissions on bobreview.txt

- `chmod 640 /management/bobreview.txt`
- Result: owner (alice) = rw, group (management = alice) = r only, other (bob/charlie) = nothing
- This satisfies: only Alice can modify it; only Management can read it

## Step 13: Verify everything (Deliverable 1)

Run all four as root, one screenshot:

- `ls -ld /marketing`
- `ls -l /marketing`
- `ls -ld /management`
- `ls -l /management`

## Step 14: Test Rule 1 — only Marketing can view newproducts.txt

- `su - charlie -c 'cat /marketing/newproducts.txt'` → should **succeed** (Charlie is in Marketing)
- `su - alice -c 'cat /marketing/newproducts.txt'` → should **fail** with Permission denied (Alice is not in Marketing)


## Step 15: Test Rule 2 — Bob and Charlie can read, only Bob can modify

- `su - bob -c 'echo "new product line" >> /marketing/newproducts.txt'` → should **succeed** (Bob is the file owner, has write)
- `su - charlie -c 'echo "new product line" >> /marketing/newproducts.txt'` → should **fail** (Charlie only has group read, no write)


## Step 16: Test Rule 3 — only Alice can modify bobreview.txt, only Management can read it

- `su - alice -c 'echo "annual review" >> /management/bobreview.txt'` → should **succeed** (Alice is the file owner, has write)
- `su - bob -c 'cat /management/bobreview.txt'` → should **fail** (Bob is not in Management, no read access)
