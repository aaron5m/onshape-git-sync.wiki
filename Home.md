# onshape-git-sync

```
    ONSHAPE DOCUMENT <----cron------> AWS EC2 / LOCAL -------push------> GITHUB

           .                            __..--"""""""""""::|     #####################
          /=\\       A          __..--""          _..--""  |     # ################# #
         /===\ \   < + >      .:________________.:| |      |     # # Github/u/repo # #
        /=====\' \   v        |       ______    ||| |    ()|     # #  /snapshots/  # #
       /=======\'' \          | __===::::::===__||| |()    |     # #     README.md # #
      /=========\ ' '\        ||\_______________||| |      |     # #  |            # #
     /===========\' '' \      |  | '.'..''.'|    || |      |     # #  |   /\       # #
    /=============\' ' ' \    |  |/""""""""";.   || |     .'     # #  |  /  \      # #
   /===============\  ' ' /   |  :   x       '.  || |   .'       # #  | /____\     # #
  /=================\   '/    |  :   x:       :  || | .'         # #  2026 02 09   # #
 /===================\' /     | ."   x:       ". || :'           # ################# #
/=====================\/      |_:______________:_|:'             #####################
```


This project automates the synchronization of **official Onshape document versions** to a GitHub repository. It is designed to showcase:

- Versioned tracking of CAD documents.
- Branching and workflow discipline.
- Automated export and commit processes.
- Clear documentation of changes over time.

Using this repository in tandem with your Onshape progress yields an automatically updated journal of snapshots for you or anyone on your team to see at:  
[https://github.com/your-username/onshape-git-sync/tree/main/snapshots](https://github.com/aaron5m/onshape-git-sync/tree/main/snapshots)