<!--lint disable no-html-->

# Week 1

### Prerequisites

Finish the following prerequisites before this week’s lab.
It is not possible to partake in lab if these are not completed.

*   [Text Editor](#text-editor)
*   [Subshell](#subshell)
*   [Git](#git)
*   [GitHub](#github)
*   [Slack](#slack)

#### Text Editor

If you don’t have one yet, install a text editor.
[Atom](https://atom.io) or [Sublime](https://www.sublimetext.com) are good
choices.
Other ones, like VS Code, are nice but lecturers may not be able to help you
with problems.

#### Subshell

If you’re on Windows, you should upgrade to Windows 10 (64 bit) and install
the Windows Subsystem for Linux using [this
guide](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/)
(takes about 15 minutes).
Follow it until you see “Installation successful”.

Now, open CMD (hit **Start**, type **cmd**, and press **Enter**), and type
**bash** (and press **Enter**) to start Bash.

#### Git

If you installed the [Windows Subsystem for Linux](#subshell) just now, install
Git by running `apt-get install git` in Bash.

If you are not on Windows, install Git from their website, by [downloading
the latest release](https://git-scm.com).

#### GitHub

If you haven’t already, [sign up for
GitHub](https://help.github.com/articles/signing-up-for-a-new-github-account/).

Take some time to set up your [GitHub profile](https://github.com/settings/profile).
Include your name, a profile picture, and a URL to your homepage.
You’re allowed to stay anonymous online for this course by omitting sensitive
information, but a good looking GitHub profile can help you get an internship
or job later.

Connect Git and GitHub together like so:

```sh
git config --global user.name "Mona Lisa"
git config --global user.email "mona@lisa.com"
```

Use the same email for Git as you used to sign up for GitHub.

#### Slack

Sign up for our Slack workspace on `cmda-tech.slack.com`.
Get invited by clicking on the invite link on our [class page on
Moodle][moodle-be].
Join the `Project` channel in our workspace.

Get your Slack set up properly, and then send your lecturer a direct message
including your **real name**, **student number**, **class**, and **GitHub
username**.
We’ll use this info to link your GitHub and Slack to our administration files.

---