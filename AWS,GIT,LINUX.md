cntrl+c- to terminate process used generally  wen its hung
pwd-present directory
rm 
rm -rf 
mkdir
tail
head
nano


pwd prints working directory (prints to screen, ie displays the full path, or your location on the filesystem)
ls lists contents of current directory
ls –ll istscontents of current directory with extra detailsls 
/home/user/*.txtlists all files in /home/user ending in .txt
cdchange directory to your home directory
cd ~change directory to your home directory
cd /scratch/userchange directory to user on scratch 
cd -change directory to the last directory you were in before changing to wherever you are now
mkdir mydirmakes a directory called mydir
echo"hhh" for printing
echo"hekko" >sas.tx
cat sas.txt to see conrent in sas
ps-eaf alll process running
top list of things taking amount of resource like memory,speed ...like 
whoami to show user name
mv file1 ../ to move file 1 up mv can be used for rename(mv file file2) and move

gitttttttttttttttttttttttttttttttttttttttttt
commit fd5990aa01d6d8f7de8f99cb3ecf88c27c3cd48c
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:01 2020 +0530

    Delete music.css

commit d5bdd27fca0a81f87f17961728d581910c59964f
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 15:26:33 2020 +0530

    Update music.html

...skipping...

    Create index.html

commit 48ac3da07e5ff80fae8aeac6381a866d3370fce7
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Sat Sep 19 18:33:04 2020 +0530

    Create readme.md

commit 9fab06be05629c8e7b8cee9736e07ef12a096383
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:15 2020 +0530

    Delete music.html

commit fd5990aa01d6d8f7de8f99cb3ecf88c27c3cd48c
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:01 2020 +0530

    Delete music.css

commit d5bdd27fca0a81f87f17961728d581910c59964f
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 15:26:33 2020 +0530

    Update music.html

commit 694e64a46e2b79e57ef2cb3d076b1cfaa68b3840
...skipping...
    Create index.html

commit 48ac3da07e5ff80fae8aeac6381a866d3370fce7
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Sat Sep 19 18:33:04 2020 +0530

    Create readme.md

commit 9fab06be05629c8e7b8cee9736e07ef12a096383
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:15 2020 +0530

    Delete music.html

commit fd5990aa01d6d8f7de8f99cb3ecf88c27c3cd48c
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:01 2020 +0530

    Delete music.css

commit d5bdd27fca0a81f87f17961728d581910c59964f
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 15:26:33 2020 +0530

    Update music.html

commit 694e64a46e2b79e57ef2cb3d076b1cfaa68b3840
Author: sashank12-hub <58355991+sashank12-hub@u...skipping...
commit b378bec2989d50c7aa82f31d298a67a0d4904dc6
Author: sashank12-hub <58355991+sashank12-hub@u
sers.noreply.github.com>
Date:   Sat Sep 19 18:37:24 2020 +0530

    Create index.html

commit 48ac3da07e5ff80fae8aeac6381a866d3370fce7
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Sat Sep 19 18:33:04 2020 +0530

    Create readme.md

commit 9fab06be05629c8e7b8cee9736e07ef12a096383
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:15 2020 +0530

    Delete music.html

commit fd5990aa01d6d8f7de8f99cb3ecf88c27c3cd48c
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Wed Aug 19 16:33:01 2020 +0530

    Delete music.css

commit d5bdd27fca0a81f87f17961728d581910c59964f
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>

$ git show
commit b378bec2989d50c7aa82f31d298a67a0d4904dc6
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Sat Sep 19 18:37:24 2020 +0530

    Create index.html

diff --git a/index.html b/index.html
new file mode 100644
index 0000000..2b4f180
--- /dev/null
+++ b/index.html
@@ -0,0 +1,45 @@
+<html>
+    <head>
+        <link rel="stylesheet" href="assign.css">
+        <link href="https://fonts.googleapis.com/css2?family=Poppins&display=swap" rel="stylesheet">
+
+        <script src="https://kit.fontawesome.com/d163abdb6b.js" crossorigin="anonymous"></script></head>
+    <body>
+        <header style="width:100%;">
+            <nav>
+               <img class="logo" src="box-logo.png" >
+
+                <ul class="list">
+               <li class="element"> <a class="...skipping...
Author: sashank12-hub <58355991+sashank12-hub@users.noreply.github.com>
Date:   Sat Sep 19 18:37:24 2020 +0530

    Create index.html

diff --git a/index.html b/index.html
new file mode 100644
index 0000000..2b4f180
--- /dev/null
+++ b/index.html
@@ -0,0 +1,45 @@
+<html>
+    <head>
+        <link rel="stylesheet" href="assign.css">
+        <link href="https://fonts.googleapis.com/css2?family=Poppins&display=swap" rel="stylesheet">
+
+        <script src="https://kit.fontawesome.com/d163abdb6b.js" crossorigin="anonymous"></script></head>
+    <body>
+        <header style="width:100%;">
+            <nav>
+               <img class="logo" src="box-logo.png" >
+
+                <ul class="list">
+               <li class="element"> <a class="menu-item" href="#">Plans</a></li>
sers.noreply.github.com>
Date:   Sat Sep 19 18:37:24 2020 +0530

    Create index.html

diff --git a/index.html b/index.html
sers.noreply.github.com>
Date:   Sat Sep 19 18:37:24 2020 +0530

    Create index.html

diff --git a/index.html b/index.html
new file mode 100644
index 0000000..2b4f180                          ">
--- /dev/null                                   m/css2?family=Poppins&display=swap" rel="stylesheet">+++ b/index.html
@@ -0,0 +1,45 @@                                m/d163abdb6b.js" crossorigin="anonymous"></script></head>+<html>+    <head>
+        <link rel="stylesheet" href="assign.css
">                                              png" >+        <link href="https://fonts.googleapis.com/css2?family=Poppins&display=swap" rel="stylesh
eet">                                           enu-item" href="#">Plans</a></li>
+
+        <script src="https://kit.fontawesome.colass="menu-item"href="#">Blog</a></li>
m/d163abdb6b.js" crossorigin="anonymous"></scriplass="menu-item"href="#">Job</a></li>t></head>                                       lass="menu-item"href="#">Features</a></li>
+    <body>
+        <header style="width:100%;">           button></div>
+            <nav>+               <img class="logo" src="box-logo.>
png" >
+
+                <ul class="list">
+               <li class="element"> <a class="menu-item" href="#">Plans</a></li>
+
+                    <li class="element">   <a class="menu-item"href="#">Blog</a></li>
+                    <li class="element">   <a class="menu-item"href="#">Job</a></li>
+                    <li class="element">   <a class="menu-item"href="#">Features</a></li>
+                </ul>
+               <div> <button id="btn">Sign in</button></div>
+               <div class="bar">
+               <i class="fas fa-bars"></i></div>
+             </nav></header>
a82f31d298a67a0d4904dc6
8355991+sashank12-hub@users.noreply.github.com>
:24 2020 +0530



b/index.html







esheet" href="assign.css">
ps://fonts.googleapis.com/css2?family=Poppins&di

tps://kit.fontawesome.com/d163abdb6b.js" crossor

width:100%;">

ss="logo" src="box-logo.png" >

ss="list">
s="element"> <a class="menu-item" href="#">Plans

 class="element">   <a class="menu-item"href="#"
 class="element">   <a class="menu-item"href="#"
 class="element">   <a class="menu-item"href="#"

a82f31d298a67a0d4904dc6
8355991+sashank12-hub@users.noreply.github.com>
:24 2020 +0530



b/index.html







esheet" href="assign.css">
ps://fonts.googleapis.com/css2?family=Poppins&di

tps://kit.fontawesome.com/d163abdb6b.js" crossor

width:100%;">

ss="logo" src="box-logo.png" >

ss="list">
s="element"> <a class="menu-item" href="#">Plans

 class="element">   <a class="menu-item"href="#"
:
[1]+  Stopped                 git show
ls
ls
assign.css        CSS
assign.html       index.html
assignment-3.png  landing-section.png
box-logo.png
$ cd/root/
-bash: cd/root/: No such file or directory
$ pwd
/EdYoda-HTML-CSS-Modules
$ cd /root/
$ ls
EdYoda-HTML-CSS-Modules
$ mkdir edyoda
$ cd edyoda/
$ vim hello.py
$ cat hello.py
print("hello world")
$ cp hello.py hello2.py
$ ls
hello2.py  hello.py
$ ls -a
.  ..  hello2.py  hello.py
$ git init
Initialised empty Git repository in /root/edyoda/.git/
$ ls -a
.  ..  .git  hello2.py  hello.py
$ git add hello.py
$ git add hello2.py
$ git commit

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got'root@host01.(none)')
$ git config --global user.email "chavalysashank@gmail.com"
$ ^C
$  git config --global user.name "sashank12-hub"
$ /
-bash: /: Is a directory
$ git config --global user.name "sashank12-hub"
$ git commit -m "learing to create"
[master (root-commit) 7a799bb] learing to create
 2 files changed, 2 insertions(+)
 create mode 100644 hello.py
 create mode 100644 hello2.py
$ git remote add origin https://github.com/sashank12-hub/edyoda.git
$
$
$
$ git push -u origin masterUsername for 'https://github.com': sashank12-hub
Password for 'https://sashank12-hub@github.com':
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/sashank12-hub/edyoda.git/'
$ ^C
$  git push -u origin master
Username for 'https://github.com': sashank12-hub
Password for 'https://sashank12-hub@github.com':
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/sashank12-hub/edyoda.git/'
$  git push -u origin master
Username for 'https://github.com': sashank12-hub
Password for 'https://sashank12-hub@github.com':
Counting objects: 3, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 247 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/sashank12-hub/edyoda.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
----------------------------------------------------------------------------------------------------