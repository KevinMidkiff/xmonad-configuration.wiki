# SSH Agent
## Xmonad
To add SSH Agent into xmonad, change the line
```sh
exex xmonad
```

To:
```sh
ssh-agent xmonad
```

This will enable the keys added through the <code>ssh-add</code> command to not have to
be manually typed in every time you want to interact with the remote repository.

## Bash
To enable the SSH agent in bash when you have SSH'ed into your system, add the following
code to your <code>~/.bashrc</code>, or on some systems <code>~/.bash_profile</code>

```sh
function start_agent {
    /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
    chmod 600 "${SSH_ENV}"
    . "${SSH_ENV}" > /dev/null
    /usr/bin/ssh-add;
}

# Source SSH settings, if applicable
SSH_ENV="$HOME/.ssh/environment"
if [ -f "${SSH_ENV}" ]; then
    . "${SSH_ENV}" > /dev/null
    ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
        start_agent;
    }
else
    start_agent
fi
```
> **SOURCE:** http://stackoverflow.com/questions/18880024/start-ssh-agent-on-login