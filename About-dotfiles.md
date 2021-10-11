My collection of dotfiles used for configuration.

## .bash_aliases File

The .bash_aliases file is the default way for bash to find a user's custom added aliases and functions. The .bash_aliases file just needs to be copied to a user's home directory where the .bashrc is located. It is heavily commented and should provide good reference. 

**NOTE:** Some aliases & functions in the .bash_aliases file are macOS or Linux environment specific.

**INFO** For a down-the-rabbit-hole view into startup bash profile files, visit [here](https://scriptingosx.com/2017/04/about-bash_profile-and-bashrc-on-macos/)

## .bash_fancyprompt File

The .bash_fancyprompt file is a custom-created dotfile containing the shell PS1 prompt environment details and must be referenced in order to be used in the .bashrc or .bash_aliases file like this:

```
if [ -f ~/.bash_fancyprompt ]
then
  . ~/.bash_fancyprompt
fi
```

**NOTE:** My .bash_aliases file already has that reference so no changes are necessary if my .bash_aliases is used.

## Cloning Into a Non-Empty Home Directory

Non-destructively clone the repo into a non-empty home directory on an linux style server. 

**WARNING:** Before doing the following steps, rename any possibly conflicting files in your home directory compared to the files in the repo for possible merge later.

Log into server as user and change to the user's non-empty home directory:

```
cd ~
```

Initialize an empty git repo inside the home directory:

```
git init
```

Add the remote origin to the newly created git initialization:

```
git remote add origin https://github.com/scottnunemacher/dotfiles.git
```

Fetch the newest data from the repo (this doesn't move any new files into home yet, just gets the data about the files to be moved into the home directory):

```
git fetch
```

The next command WILL move/clone data (actually just catches up the home directory with the repos remote origin/main current branch). The repo's .gitignore file will prevent tracking anything in the home directory and will only track repo files. See for yourself the .gitignore file in the repo to understand.

```
git checkout -t origin/main
```

You are now up to date with 'origin/main'.

Add your Git Credentials Name:

```
git config user.name "Your Name"
```

Add your Git Credentials Email:

```
git config user.email "your@email.com"
```

Done.

# Extra

Want to stop (local only) tracking one certain FILE? Run: 

```
git update-index --assume-unchanged FILE
```

No future (local only) tracking will take place of FILE.

Change your mind and want to track FILE again? Run the following which will remove your local ignore-tracking and reset to origin/main:

**WARNING:** this will catch you up to origin/main too if behind, but throw away any local changes you've made. Careful.

```
git reset --hard origin/main
```

> Cloning into a non-empty directory...
>
> amiright?!
>
> —Scott

I hope this helps someone. Enjoy.

Clone | Copy | Edit your ❤️ out.

## License

MIT License

Copyright (c) 2020 Scott Nunemacher

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
