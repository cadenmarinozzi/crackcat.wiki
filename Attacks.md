# Attack Types
crackcat currently has 2 attack types, dictionary and rules. Both attacks read from a dictionary but rules takes on a different approach to optimize the dictionary. Both attacks have a time complexity of O(N * M / T). N being the dictionary length, M being the password list length and T being the number of threads. We divide by T since each thread is run in parallel. The space complexity is O(N * M).

## Dictionary
The dictionary attack method compares hashed passwords in a dictionary to the hashed passwords in the password list.

## Rules
The rules attack method takes a set of rules and applies them to the dictionary. Most rules are compatible with hashcat and John The Ripper but more are to be implemented soon. Here are the current rules that have been implemented:

let entry equal Th1sP4ssw0rd234
":".....: Passes over the current entry. ex: Th1sP4ssw0rd234\n
"l".....: Converts the entry to all lowercase. ex: th1sp4ssw0rd234\n
"u".....: Converts the entry to all uppercase. ex: TH1SP4SSW0RD234\n
"c".....: Capitalizes the first character of the entry and changes the rest of the entry to lowercase. ex: Th1sp4ssw0rd234\n
"C".....: Makes the first character of the entry lowercase and capitalizes the rest of the entry. ex: tH1SP4SSW0RD234\n
"t".....: Toggles the case of the entry. ex: tH1Sp4SSW0RR234\n
"TN"....: Toggles the case of the character at position N of entry. ex: "T4", Th1sp4ssw0rd234\n
"r".....: Reverses the characters of the entry. ex: 432d40wss4Ps1hT\n
"d".....: Duplicates the entry. ex: Th1sP4ssw0rd234Th1sP4ssw0rd234\n
"pN"....: Duplicates the entry N times. ex: "p3", Th1sP4ssw0rd234Th1sP4ssw0rd234Th1sP4ssw0rd234\n
"f".....: Mirrors the password on the x axis. ex: Th1sP4ssw0rd234432d40wss4Ps1hT\n
"{".....: Puts the first character of the entry at the end of the entry. ex: h1sP4ssw0rd234T\n
"}".....: Puts the last character of the entry at the end of the entry. ex: 4Th1sP4ssw0rd23\n
"$X"....: Puts X at the end of the entry. ex: "$K", Th1sP4ssw0rd234K\n
"^X"....: Puts X at the start of the entry. ex: "^L", LTh1sP4ssw0rd234\n
"[".....: Removes the first character of the entry. ex: h1sP4ssw0rd234\n
"]".....: Removes the last character of the entry. ex: Th1sP4ssw0rd23\n
"DN"....: Removes the character at position N of the entry. ex: "D4", Th1s4ssw0rd234\n
"xNM"...: Removes the characters before the position N of entry and the characters after the position M of entry. ex: x38, P4ssw\n
"ONM"...: Removes the characters between position N of the entry and the position M of the entry. ex: "O26", Th1sw0rd234\n
"iNX"...: Adds x at position N of the entry. ex: i7R, Th1sP4ssRw0rd234\n
"oNX"...: Adds x at position N of the entry and removes the character currently at that position. ex: "o9j", Th1sP4sswjrd234\n
"'N"....: Removes the characters after the position N of the entry. ex: "'4", Th1sP\n
"sXY"...: Replaces all X's in the entry with Y. ex: "ssE", Th1sP4EEw0rd234\n
"@X"....: Removes all X's from the entry. ex: "@r", Th1sP4ssw0d234\n
"zN"....: Duplicates the first character of the entry N times. ex: "z5", TTTTTTh1sP4ssw0rd234\n
"ZN"....: Duplicates the last character of the entry N times. ex: "Z7", Th1sP4ssw0rd2344444444\n
"q".....: Duplicates the characters of the entry. ex: TThh11ssPP44ssssww00rrdd223344\n
"XNMI"..: Takes a substring of the current entry in the memory from position N to the position M and puts it at position I of the current entry. ex: "X265", Th1sP4sP4sssw0rd234\n
"4".....: Puts the current entry in the memory at the end of the entry.\n
"6".....: Puts the current entry in the memory at the start of the entry.\n
"M".....: Sets the current memory entry to the current entry.\n

### Example Rules
l r [ } p2....................: t32dr0wss4ps1ht32dr0wss4ps1h\n
c $1 $2 $3....................: Th1sp4ssw0rd234123\n
u ] ] ] $1 $2 $3 s1i s4a s0o..: THiSPaSSWoRD123\n
M $5 $6 $7 d 4................: 567Th1sP4ssw0rd234Th1sP4ssw0rd234\n