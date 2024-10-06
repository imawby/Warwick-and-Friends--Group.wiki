# Navigation

## `ls`

Perhaps the most used command is `ls` this will list the contents of your directory

```
[imawby@lapx commandLineTutorial]$ ls
aDirectory  aTextFile.txt  anExecutable.sh  anotherDirectory
```

We can get more information by using `ls -lth`

```
[imawby@lapx commandLineTutorial]$ ls -lth
total 2.0K
-rwxr-xr-x 1 imawby imawby 0 Sep 18 14:31 anExecutable.sh
drwxr-xr-x 2 imawby imawby 2 Sep 18 14:31 anotherDirectory
-rw-r--r-- 1 imawby imawby 0 Sep 18 14:31 aTextFile.txt
drwxr-xr-x 2 imawby imawby 2 Sep 18 14:31 aDirectory
```

(these items will often be shown in different colours depending on their type i.e. directory/file/executable)

## `cd`

`cd` changes directory

```
[imawby@lapx commandLineTutorial]$ cd anotherDirectory/
[imawby@lapx anotherDirectory]$ ls
aROOTMacro.C  aTextFile.txt  anOutputTree.root
```

As an aside `../` means 'the directory beneath the directory I'm in'. So we can do `cd ../` to move back a directory 

```
[imawby@lapx anotherDirectory]$ cd ../
[imawby@lapx commandLineTutorial]$ ls
aDirectory  aTextFile.txt  anExecutable.sh  anotherDirectory
```

Another helpful command is `cd -` which means 'return to the previous directory I was in'

```
[imawby@lapx commandLineTutorial]$ cd -
/home/lar/imawby/commandLineTutorial/anotherDirectory
[imawby@lapx anotherDirectory]$ ls
aROOTMacro.C  aTextFile.txt  anOutputTree.root
```

We can also move to our home directory with `cd ~`

```
[imawby@lapx anotherDirectory]$ cd ~
[imawby@lapx ~]$ ls
Hierarchy_GNN             commandLineTutorial  event160.root  event39.root  newVertexing                                                                                             run_VisualiseSlice.fcl   vnc
Ivysaurus                 deepan               event2.root    event6.root   nu_dune10kt_1x2x6_1413_998_20230826T184801Z_gen_g4_detsim_hitreco__20240229T163039Z_reco2_ccnutree.root  test
TMVAClassification.C      event0.root          event21.root   event66.root  oldVertexing                                                                                             test.root
VisualiseSlice.root       event1.root          event27.root   event89.root  reco_stage_2_hist.root                                                                                   tmva_class_example.root
VisualiseSlice_module.cc  event109.root        event28.root   ishanee       reco_stage_2_hist_cheat.root                                                                             validation
ccnutree_0.root           event12.root         event30.root   junk          reco_stage_2_hist_cheatTrackShower.root                                                                  visualisationTool
```

yes... my home area does have a lot of trash in it. 

## `pwd`

Okay with all this moving it can be hard to work out where we are. The command `pwd` will print to terminal the full path of the directory that you are in 

```
[imawby@lapx anotherDirectory]$ pwd
/home/lar/imawby/commandLineTutorial/anotherDirectory
```

# Modifiers

* You can make a new directory with `mkdir <name_of_directory>`

* You can remove a file 

# Command line keyboard shortcuts

'Boooo, I can't use my mouse so it takes me ages to move around on the command line'. No fear! There's lots of keyboard shortcuts that make your like easier. 

## The tab auto-complete

* If you hit the tab, it may auto-complete your line. e.g. if I wrote `cd /home/lar/imawby/commandLineTutorial/anotherDirectory/aTex` and hit tab, my line would auto-complete to `cd /home/lar/imawby/commandLineTutorial/anotherDirectory/aTextFile.txt`. 
* If there are possible matches for your command, you'll have to hit tab twice. You'll then see a list of options e.g. if I typed `cd /home/lar/imawby/commandLineTutorial/anotherDirectory/a` and hit my tab key twice I would be given:
```
aROOTMacro.C       aTextFile.txt      anOutputTree.root 
```

## Making your life easier

* It's quicker to start directory/file names with a lower case letter - then you don't have to faff around with your shift key.

* When on the command line you can hit the up arrow key to see previous commands that you ran (i.e. loop through your bash history). These will be shown in chronological order. You can print the entirety of your bash history with the command `history`.

* You can add [these lines](https://github.com/imawby/Warwick-and-Friends--Group/wiki/bash_history) to your `~/.inputrc` file to allow you to modify the up arrow bash history search such that it only shows commands that begin with the characters you've already typed on your command line.

## Moving around the command line

These overlap with the keyboard shortcuts in emacs (the best text editor)

* Ctrl-a will take you to the start of the line

* Ctrl-e will take you to the end of the line

* Esc-f will jump you forwards an entire word

* Esc-b will jump you backwards an entire word

# Modifiers


GREP

# ROOT
