#!/usr/bin/env bash
#using cut command and wile loop 
#cut -d ':' -f1,3,6 /etc/passwd
cut -d ':' -f1,3,6 /etc/passwd | while read line;do
echo "$line"
done