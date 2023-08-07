# Quick
To launch with any of these options, use for example
```
python ui.py --bind -s
```
This would launch the gradio ui as a sharable binding interface proxied by huggingface over the internet.

# Options
```
--bind -b
```
Launches the interface as a binding server aka listening server. When a server is set up in this way, it listens on every network interface available on the host machine.

```
--share -s
```
Shares the interface over the internet via huggingface proxy and creates a link you can give to friends so they can make cool stuff too.