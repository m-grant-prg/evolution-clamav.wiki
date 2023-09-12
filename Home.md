# Incoming mail filters for Evolution which scan for viruses with ClamAV
Please navigate the wiki via the Page List to the right.

## Project Description
The project consists of bash scripts which can be used as filters to scan 
incoming mail with ClamAV in Evolution. There is a script which scans the mail
in the foreground and one that utilises the ClamAV daemon.

## Design
The scripts use clamscan or clamdscan to scan stdin  depending on whether foreground or daemon processing is desired.

Blog
----
Occasionally useful blogs about my projects and development and packaging environments can be found at:
[https://techmiscellany.hashnode.dev/](https://techmiscellany.hashnode.dev/)
