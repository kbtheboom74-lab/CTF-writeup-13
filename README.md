# CTF-writeup-13


CTF Writeup: First Find
Companion challenge to First Grep — same overall idea of "here's the right tool for the job," except this time the flag isn't hiding inside a wall of text, it's hiding somewhere inside a maze of nested folders.

How I Approached It
Grabbed the provided zip file, extracted it, and took a look at what unpacked. Instead of one flat folder full of files, I got a directory structure that just kept going deeper — folders inside folders inside folders, several layers down, most of them with plain, forgettable, similar-sounding names that made it hard to tell at a glance which branch actually had anything useful in it.

What Was Actually Going On
Digging through that many nested folders one cd and ls at a time would've eaten a ton of time, and honestly, that's clearly the whole point of the exercise — the challenge is designed to punish manual navigation and nudge you toward the find command, which is built exactly for locating a specific file somewhere inside an unknown, deep directory tree without you having to walk it by hand.

How I Solved It
From the top-level extracted folder, I ran find . -name uber-secret.txt (matching whatever the actual target filename was), and it returned the complete relative path straight away — something several folders deep, way further than I would've wanted to manually click or cd through. cat-ed that file directly using the path find handed me, and the flag was sitting right there in plain text. (A recursive grep -r across the whole tree searching for "picoCTF" would've worked as a backup approach too, but find felt like the tool the challenge was actually built around.)

What I Took Away From It
find exists precisely for this situation — locating a specific file buried somewhere in a large, deep, unfamiliar folder structure without manually exploring level by level. It's dramatically faster than clicking or cd-ing your way down by hand, especially once a directory tree gets more than two or three levels deep.
